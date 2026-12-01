# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Go 1.21+ (module `github.com/ariefmaulidy/test-loan-service`, standard library only).

```bash
go run ./cmd/http          # start the server on :8080
go build ./...             # compile everything
go vet ./...               # static checks (no other linter is configured)
go test ./...              # run all tests
go test ./usecase/loan -run TestName -v   # run a single test
```

There are no tests in the repo yet. The natural place for them is `usecase/loan`, where the business rules live. The domain interfaces make it easy to swap in fakes.

## Architecture

A lifecycle service for loan requests, split into layers: `handler → usecase → domain`. It uses only the standard library (`net/http` ServeMux, with no router or framework).

**Wiring:** `server.InitDependencies()` (server/server.go) builds every dependency by hand and returns a `CommonDependency`. `server/http.New` registers the handler's routes on a `ServeMux`. To add a dependency, construct it there and pass it into `loan.NewUsecase`.

**Handler (`handler/loan`):** parses requests and maps errors to status codes. It does not decide anything about business state. The JSON endpoints are create and invest. Approve and disburse take `multipart/form-data` (32 MB in-memory limit) with file fields `proof` and `signed_agreement`. If a file part has no `Content-Type`, the handler detects it from the first 512 bytes and joins those bytes back onto the stream with `io.MultiReader`. `writeUsecaseError` turns every usecase error into **400**, except context cancellation or deadline errors, which become **499**. No typed or sentinel errors exist yet, so 404 or 409 responses would first need error types in the usecase.

**Usecase (`usecase/loan`):** one `Usecase` struct holds all business logic and depends only on interfaces: `LoanRequestDomainItf`, `InvestmentDomainItf`, `storage.Uploader`, `notification.EmailSender` and `document.AgreementGenerator`. Input checks and default values are in `validation.go`; for example, `Rate` defaults to 10, `ROI` to 8 and `State` to `proposed` when they are zero or empty. The allowed MIME types are in `model.go`.

**Domain (`domain/*`):** each entity package (`loan_request`, `investment`) is made of:
- `model.go`: the struct, plus the state constants for loans.
- `interface.go`: two interfaces, the domain-level `*DomainItf` and the storage-level `*ResourceItf`, whose methods end in `DB`.
- `<entity>.go`: domain methods that pass through to `Resource`.
- `dummy_db.go`: an in-memory map guarded by a `sync.RWMutex`. New IDs are computed as max(existing ID) + 1.

To add a real database, implement the `*DB` methods on `Resource`. `storage`, `notification` and `document` each hold one interface plus a dummy implementation. The uploader and agreement generator return random `dummyimage.com` URLs, and the email sender prints to stdout. All data is lost when the server restarts.

### Loan state machine

`proposed → approved → invested → disbursed`, with the rules enforced in `usecase/loan/loan.go`:
- **Approve:** only from `proposed`. It sets `ApprovedDate`, `Metadata.PictureProofURL` and `ApproverEmployeeID`.
- **Invest:** only allowed while the loan is `approved`. The total investment may not go above `Principal`. When the total reaches `Principal`, the same call generates the agreement URL, moves the loan to `invested` and emails every investor at `investor-<id>@example.com`. Errors from listing the investments and from sending emails are ignored.
- **Disburse:** only from `invested`. It sets `DisbursedDate`, `Metadata.SignedAgreementLetterURL` and `DisburserEmployeeID`.

Information specific to each state is stored in `LoanRequest.Metadata`, not in separate tables.

### Things to know before changing behavior

- **No authentication.** The caller's identity and role (`current_user_id`, `role` = `borrower` | `investor` | `staff`) come straight from the query string, form or JSON body. Which loans each role can see is filtered in `GetLoanRequestList`.
- **Upload before the state check.** Approve and disburse upload the file *before* they load the loan and check its state, so a request that is rejected still uploads the file.
- **Invest is not atomic.** The total funded is read, checked and then written across separate domain calls, with no lock around all three. Two investments arriving at the same time could together go above the principal.
- **Handler uses the concrete type.** The handler depends on the concrete `*loanuc.Usecase`, not on `UsecaseItf`.
- **Context check at the start.** Every method in every layer opens with a non-blocking `select { case <-ctx.Done(): ... default: }`. New methods should follow the same pattern.
- **Indonesian comments.** Some comments in the code are written in Indonesian.
