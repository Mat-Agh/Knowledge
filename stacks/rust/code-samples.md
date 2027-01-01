# Rust code samples

**Status:** Active
**Last updated:** 2027-01-01

One feature, "create a note", through every layer. The full set compiles on
edition 2024 with the [workspace lints](testing-and-quality.md#lints); files that
only declare modules, plain ids and the response shapes are left out.

## Folder tree

```text
apps/notes-service/src/
  main.rs
  wiring/note_wiring.rs
crates/core/contracts/src/coded_error.rs
crates/core/web/src/{api_json,problem_details,problem_dto,problem_error}.rs
crates/features/note/
  domain/src/
    model/{member_id,note,note_id,note_title}.rs
    repository/note_repository.rs
    usecase/create_note_use_case/{create_note_command,create_note_use_case_trait,create_note_use_case_impl}.rs
    error/{create_note_error,repository_error}.rs
    di.rs
  data/src/
    entity/note_entity.rs
    mapper/note_entity_mapper.rs
    repository/note_repository_impl.rs
    di.rs
  presentation/src/
    controller/note_controller.rs
    dto/{create_note_request_dto,note_response_dto}.rs
    mapper/{note_response_mapper,problem_mapper}.rs
    principal.rs
tools/src/{main,architecture}.rs
```

## Domain

`crates/features/note/domain/src/lib.rs`

```rust
//! Note rules: models, persistence interfaces and use cases. No framework types.
pub mod di;
mod error;
mod model;
mod repository;
mod usecase;

pub use error::{CreateNoteError, RepositoryError};
pub use model::{MemberId, Note, NoteId, NoteTitle, NoteTitleError};
pub use repository::NoteRepository;
pub use usecase::create_note_use_case::{CreateNoteCommand, CreateNoteUseCase};
```

`crates/features/note/domain/src/model/note_title.rs`

```rust
/// A trimmed, non-empty title of at most `NoteTitle::MAX_CHARS` characters.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct NoteTitle(String);

impl NoteTitle {
    pub const MAX_CHARS: usize = 120;

    #[must_use]
    pub fn as_str(&self) -> &str {
        &self.0
    }
}

impl TryFrom<String> for NoteTitle {
    type Error = NoteTitleError;

    fn try_from(value: String) -> Result<Self, Self::Error> {
        let trimmed = value.trim();
        if trimmed.is_empty() {
            return Err(NoteTitleError::Empty);
        }
        if trimmed.chars().count() > Self::MAX_CHARS {
            return Err(NoteTitleError::TooLong);
        }
        Ok(Self(trimmed.to_owned()))
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, thiserror::Error)]
pub enum NoteTitleError {
    #[error("the title is empty")]
    Empty,
    #[error("the title is too long")]
    TooLong,
}
```

`crates/features/note/domain/src/repository/note_repository.rs`

```rust
use async_trait::async_trait;

use crate::{Note, RepositoryError};

#[async_trait]
pub trait NoteRepository: Send + Sync {
    /// Fails with `Conflict` when the owner already has a note with this title.
    async fn save(&self, note: &Note) -> Result<(), RepositoryError>;
}
```

`crates/features/note/domain/src/usecase/create_note_use_case/create_note_command.rs`

```rust
use crate::MemberId;

#[derive(Debug, Clone)]
pub struct CreateNoteCommand {
    /// Taken from the authenticated principal, never from the request body.
    pub owner_id: MemberId,
    pub title: String,
}
```

`crates/features/note/domain/src/usecase/create_note_use_case/create_note_use_case_trait.rs`

```rust
use async_trait::async_trait;

use super::CreateNoteCommand;
use crate::{CreateNoteError, Note};

#[async_trait]
pub trait CreateNoteUseCase: Send + Sync {
    async fn execute(&self, command: CreateNoteCommand) -> Result<Note, CreateNoteError>;
}
```

`crates/features/note/domain/src/usecase/create_note_use_case/create_note_use_case_impl.rs`

```rust
use std::sync::Arc;

use async_trait::async_trait;

use super::{CreateNoteCommand, CreateNoteUseCase};
use crate::{CreateNoteError, Note, NoteId, NoteRepository, NoteTitle};

pub(crate) struct CreateNoteUseCaseImpl {
    pub(crate) note_repository: Arc<dyn NoteRepository>,
}

#[async_trait]
impl CreateNoteUseCase for CreateNoteUseCaseImpl {
    async fn execute(&self, command: CreateNoteCommand) -> Result<Note, CreateNoteError> {
        let note = Note {
            id: NoteId::new(),
            owner_id: command.owner_id,
            title: NoteTitle::try_from(command.title)?,
        };
        self.note_repository.save(&note).await?;
        Ok(note)
    }
}
```

`crates/features/note/domain/src/error/repository_error.rs`

```rust
#[derive(Debug, thiserror::Error)]
pub enum RepositoryError {
    #[error("a unique rule was broken")]
    Conflict,
    #[error("storage is unavailable")]
    Unavailable(#[source] Box<dyn std::error::Error + Send + Sync>),
}
```

`crates/features/note/domain/src/error/create_note_error.rs`

```rust
use contracts::CodedError;

use super::RepositoryError;
use crate::NoteTitleError;

#[derive(Debug, thiserror::Error)]
pub enum CreateNoteError {
    #[error(transparent)]
    InvalidTitle(#[from] NoteTitleError),
    #[error("the owner already has a note with this title")]
    DuplicateTitle,
    #[error(transparent)]
    Repository(RepositoryError),
}

impl From<RepositoryError> for CreateNoteError {
    fn from(error: RepositoryError) -> Self {
        match error {
            RepositoryError::Conflict => Self::DuplicateTitle,
            other @ RepositoryError::Unavailable(_) => Self::Repository(other),
        }
    }
}

impl CodedError for CreateNoteError {
    fn code(&self) -> &'static str {
        match self {
            Self::InvalidTitle(NoteTitleError::Empty) => "note_title_empty",
            Self::InvalidTitle(NoteTitleError::TooLong) => "note_title_too_long",
            Self::DuplicateTitle => "note_title_taken",
            Self::Repository(_) => "dependency_unavailable",
        }
    }
}
```

`crates/features/note/domain/src/di.rs`

```rust
//! Wiring: the only place that names an implementation.
use std::sync::Arc;

use crate::usecase::create_note_use_case::CreateNoteUseCaseImpl;
use crate::{CreateNoteUseCase, NoteRepository};

#[must_use]
pub fn create_note_use_case(
    note_repository: Arc<dyn NoteRepository>,
) -> Arc<dyn CreateNoteUseCase> {
    Arc::new(CreateNoteUseCaseImpl { note_repository })
}
```

## Data

`crates/features/note/data/src/entity/note_entity.rs`

```rust
use uuid::Uuid;

/// One stored row.
#[derive(Debug, Clone)]
pub(crate) struct NoteEntity {
    pub(crate) id: Uuid,
    pub(crate) owner_id: Uuid,
    pub(crate) title: String,
}
```

`crates/features/note/data/src/mapper/note_entity_mapper.rs`

```rust
use note_domain::Note;

use crate::entity::NoteEntity;

impl From<&Note> for NoteEntity {
    fn from(note: &Note) -> Self {
        Self {
            id: note.id.0,
            owner_id: note.owner_id.0,
            title: note.title.as_str().to_owned(),
        }
    }
}
```

`crates/features/note/data/src/repository/note_repository_impl.rs`

```rust
use std::collections::HashMap;

use async_trait::async_trait;
use note_domain::{Note, NoteRepository, RepositoryError};
use tokio::sync::Mutex;
use uuid::Uuid;

use crate::entity::NoteEntity;

/// Keeps rows in memory. A database version has the same shape, holds the pool
/// and maps driver errors to `RepositoryError`.
#[derive(Default)]
pub(crate) struct NoteRepositoryImpl {
    rows: Mutex<HashMap<Uuid, NoteEntity>>,
}

#[async_trait]
impl NoteRepository for NoteRepositoryImpl {
    async fn save(&self, note: &Note) -> Result<(), RepositoryError> {
        let entity = NoteEntity::from(note);
        // One lock for check and insert. A database uses a unique constraint.
        let mut rows = self.rows.lock().await;
        if rows
            .values()
            .any(|row| row.owner_id == entity.owner_id && row.title == entity.title)
        {
            return Err(RepositoryError::Conflict);
        }
        rows.insert(entity.id, entity);
        Ok(())
    }
}
```

`crates/features/note/data/src/di.rs`

```rust
use std::sync::Arc;

use note_domain::NoteRepository;

use crate::repository::NoteRepositoryImpl;

#[must_use]
pub fn note_repository() -> Arc<dyn NoteRepository> {
    Arc::new(NoteRepositoryImpl::default())
}
```

## Presentation

`crates/features/note/presentation/src/dto/create_note_request_dto.rs`

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub(crate) struct CreateNoteRequestDto {
    pub(crate) title: String,
}
```

`crates/features/note/presentation/src/principal.rs`

```rust
use std::future::ready;

use axum::extract::FromRequestParts;
use axum::http::StatusCode;
use axum::http::request::Parts;
use note_domain::MemberId;
use web::ProblemError;

/// Inserted by the authentication layer after it has verified the caller.
#[derive(Debug, Clone, Copy)]
pub struct Principal {
    pub member_id: MemberId,
}

impl<S: Send + Sync> FromRequestParts<S> for Principal {
    type Rejection = ProblemError;

    fn from_request_parts(
        parts: &mut Parts,
        _state: &S,
    ) -> impl Future<Output = Result<Self, Self::Rejection>> + Send {
        ready(parts.extensions.get().copied().ok_or(ProblemError {
            status: StatusCode::UNAUTHORIZED,
            code: "unauthenticated",
            detail: "Sign in first",
        }))
    }
}
```

`crates/features/note/presentation/src/mapper/problem_mapper.rs`

```rust
use axum::http::StatusCode;
use contracts::CodedError;
use note_domain::CreateNoteError;
use web::ProblemError;

pub(crate) fn to_problem(error: &CreateNoteError) -> ProblemError {
    let (status, detail) = match error {
        CreateNoteError::InvalidTitle(_) => {
            (StatusCode::UNPROCESSABLE_ENTITY, "The title is not allowed")
        }
        CreateNoteError::DuplicateTitle => (StatusCode::CONFLICT, "The title is already used"),
        CreateNoteError::Repository(cause) => {
            tracing::error!(?cause, "the note store failed");
            (StatusCode::SERVICE_UNAVAILABLE, "Try again later")
        }
    };
    ProblemError {
        status,
        code: error.code(),
        detail,
    }
}
```

`crates/features/note/presentation/src/controller/note_controller.rs`

```rust
use std::sync::Arc;

use axum::extract::State;
use axum::http::StatusCode;
use axum::routing::post;
use axum::{Json, Router};
use note_domain::{CreateNoteCommand, CreateNoteUseCase};
use web::{ApiJson, ProblemError};

use crate::Principal;
use crate::dto::{CreateNoteRequestDto, NoteResponseDto};
use crate::mapper::to_problem;

pub fn note_routes(create_note_use_case: Arc<dyn CreateNoteUseCase>) -> Router {
    Router::new()
        .route("/api/v1/notes", post(create_note))
        .with_state(create_note_use_case)
}

async fn create_note(
    State(create_note_use_case): State<Arc<dyn CreateNoteUseCase>>,
    principal: Principal,
    ApiJson(request): ApiJson<CreateNoteRequestDto>,
) -> Result<(StatusCode, Json<NoteResponseDto>), ProblemError> {
    let command = CreateNoteCommand {
        owner_id: principal.member_id,
        title: request.title,
    };
    let note = create_note_use_case
        .execute(command)
        .await
        .map_err(|error| to_problem(&error))?;
    Ok((StatusCode::CREATED, Json(NoteResponseDto::from(note))))
}
```

## Shared web errors

`crates/core/web/src/problem_error.rs`

```rust
use axum::http::StatusCode;
use axum::response::{IntoResponse, Response};

/// A failure a handler returns. `with_problem_details` writes its body.
#[derive(Debug, Clone, Copy)]
pub struct ProblemError {
    pub status: StatusCode,
    pub code: &'static str,
    /// Safe to show: never a cause, a query or a path.
    pub detail: &'static str,
}

impl IntoResponse for ProblemError {
    fn into_response(self) -> Response {
        let mut response = self.status.into_response();
        response.extensions_mut().insert(self);
        response
    }
}
```

`crates/core/web/src/problem_dto.rs`

```rust
use serde::Serialize;

/// RFC 9457 Problem Details.
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub(crate) struct ProblemDto {
    pub(crate) r#type: String,
    pub(crate) title: &'static str,
    pub(crate) status: u16,
    pub(crate) detail: &'static str,
    pub(crate) instance: String,
    pub(crate) code: &'static str,
    pub(crate) correlation_id: String,
}
```

`crates/core/web/src/problem_details.rs`

```rust
use axum::extract::Request;
use axum::http::{StatusCode, header};
use axum::middleware::{Next, from_fn};
use axum::response::{IntoResponse, Response};
use axum::{Json, Router};
use uuid::Uuid;

use crate::ProblemError;
use crate::problem_dto::ProblemDto;

/// Apply once, to the assembled router.
pub fn with_problem_details(router: Router) -> Router {
    router
        .fallback(async || ProblemError {
            status: StatusCode::NOT_FOUND,
            code: "not_found",
            detail: "No such resource",
        })
        .method_not_allowed_fallback(async || ProblemError {
            status: StatusCode::METHOD_NOT_ALLOWED,
            code: "method_not_allowed",
            detail: "The resource does not accept this method",
        })
        .layer(from_fn(render))
}

async fn render(request: Request, next: Next) -> Response {
    let instance = request.uri().path().to_owned();
    // A real service takes the id from its tracing context.
    let correlation_id = Uuid::now_v7().to_string();
    let response = next.run(request).await;
    let Some(problem) = response.extensions().get::<ProblemError>().copied() else {
        return response;
    };
    let body = ProblemDto {
        r#type: format!("https://example.invalid/problems/{}", problem.code),
        title: problem.status.canonical_reason().unwrap_or("Error"),
        status: problem.status.as_u16(),
        detail: problem.detail,
        instance,
        code: problem.code,
        correlation_id,
    };
    let content_type = [(header::CONTENT_TYPE, "application/problem+json")];
    (problem.status, content_type, Json(body)).into_response()
}
```

`crates/core/web/src/api_json.rs`

```rust
use axum::Json;
use axum::extract::{FromRequest, Request};
use axum::http::StatusCode;
use serde::de::DeserializeOwned;

use crate::ProblemError;

/// `Json` whose rejection is a Problem Details error.
#[derive(Debug)]
pub struct ApiJson<T>(pub T);

impl<S, T> FromRequest<S> for ApiJson<T>
where
    S: Send + Sync,
    T: DeserializeOwned,
{
    type Rejection = ProblemError;

    async fn from_request(request: Request, state: &S) -> Result<Self, Self::Rejection> {
        match Json::<T>::from_request(request, state).await {
            Ok(Json(value)) => Ok(Self(value)),
            Err(_) => Err(ProblemError {
                status: StatusCode::BAD_REQUEST,
                code: "validation_failed",
                detail: "The request body is not valid",
            }),
        }
    }
}
```

## App

`apps/notes-service/src/wiring/note_wiring.rs`

```rust
use axum::Router;

pub(crate) fn note_router() -> Router {
    let note_repository = note_data::di::note_repository();
    let create_note_use_case = note_domain::di::create_note_use_case(note_repository);
    note_presentation::note_routes(create_note_use_case)
}
```

`apps/notes-service/src/main.rs`

```rust
//! Composition root: load configuration, build the graph, serve, shut down.
mod wiring;

use anyhow::Context;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // A real service adds the authentication layer that inserts `Principal`.
    let router = web::with_problem_details(wiring::note_router());
    let listener = tokio::net::TcpListener::bind("127.0.0.1:8080")
        .await
        .context("cannot bind the listener")?;
    axum::serve(listener, router)
        .with_graceful_shutdown(async {
            let _ = tokio::signal::ctrl_c().await;
        })
        .await
        .context("server failed")
}
```

## Lint settings

`clippy.toml`

```toml
# Tests may unwrap and panic; production code may not.
allow-unwrap-in-tests = true
allow-expect-in-tests = true
allow-panic-in-tests = true

disallowed-methods = [
  { path = "std::env::var", reason = "configuration is loaded by the app" },
  { path = "std::env::var_os", reason = "configuration is loaded by the app" },
]
```

## Architecture guard

`tools/src/architecture.rs`

```rust
use std::collections::HashSet;
use std::path::Path;
use std::process::Command;

use anyhow::{Context, bail};
use serde::Deserialize;

/// Third-party crates a domain crate may use. Extending it is a reviewed change.
const DOMAIN_ALLOWED: &[&str] = &["async-trait", "thiserror", "uuid"];

#[derive(Deserialize)]
struct Metadata {
    packages: Vec<Package>,
    workspace_root: String,
}

impl Metadata {
    /// The workspace package of that name, if the dependency is one of ours.
    fn find(&self, name: &str) -> Option<&Package> {
        self.packages.iter().find(|package| package.name == name)
    }
}

#[derive(Deserialize)]
struct Package {
    name: String,
    manifest_path: String,
    dependencies: Vec<Dependency>,
}

#[derive(Deserialize)]
struct Dependency {
    name: String,
    /// `None` for a normal dependency, `"dev"` or `"build"` otherwise.
    kind: Option<String>,
}

#[derive(Clone, Copy, PartialEq)]
enum Place<'a> {
    App,
    Core,
    Feature { capability: &'a str, layer: &'a str },
    Other,
}

fn place<'a>(root: &str, manifest_path: &'a str) -> Place<'a> {
    let Ok(relative) = Path::new(manifest_path).strip_prefix(root) else {
        return Place::Other;
    };
    let parts: Vec<&str> = relative.iter().filter_map(|part| part.to_str()).collect();
    match parts.as_slice() {
        ["apps", ..] => Place::App,
        ["crates", "core", ..] => Place::Core,
        ["crates", "features", capability, layer, _] => Place::Feature { capability, layer },
        _ => Place::Other,
    }
}

fn allowed(from: Place<'_>, to: Place<'_>) -> bool {
    match (from, to) {
        (Place::App, Place::Core | Place::Feature { .. })
        | (Place::Core | Place::Feature { .. }, Place::Core) => true,
        (
            Place::Feature { capability, layer },
            Place::Feature {
                capability: other,
                layer: target,
            },
        ) => capability == other && layer != "domain" && target == "domain",
        _ => false,
    }
}

fn normal_dependencies(package: &Package) -> impl Iterator<Item = &Dependency> {
    package
        .dependencies
        .iter()
        .filter(|dependency| dependency.kind.as_deref() != Some("dev"))
}

/// A domain crate answers for everything it reaches through workspace crates.
fn check_domain(metadata: &Metadata, domain: &Package, violations: &mut Vec<String>) {
    let mut pending = vec![(domain, domain.name.clone())];
    let mut seen = HashSet::new();
    while let Some((package, path)) = pending.pop() {
        for dependency in normal_dependencies(package) {
            let path = format!("{path} -> {}", dependency.name);
            match metadata.find(&dependency.name) {
                Some(next) if seen.insert(&next.name) => pending.push((next, path)),
                Some(_) => {}
                None if DOMAIN_ALLOWED.contains(&dependency.name.as_str()) => {}
                None => violations.push(path),
            }
        }
    }
}

pub(crate) fn verify() -> anyhow::Result<()> {
    let output = Command::new("cargo")
        .args(["metadata", "--no-deps", "--format-version", "1"])
        .output()
        .context("cannot run cargo metadata")?;
    if !output.status.success() {
        bail!("cargo metadata failed");
    }
    let metadata: Metadata = serde_json::from_slice(&output.stdout)?;

    let root = &metadata.workspace_root;
    let mut violations = Vec::new();
    for package in &metadata.packages {
        let from = place(root, &package.manifest_path);
        for dependency in normal_dependencies(package) {
            if let Some(target) = metadata.find(&dependency.name)
                && !allowed(from, place(root, &target.manifest_path))
            {
                violations.push(format!("{} -> {}", package.name, target.name));
            }
        }
        if matches!(
            from,
            Place::Feature {
                layer: "domain",
                ..
            }
        ) {
            check_domain(&metadata, package, &mut violations);
        }
    }
    if !violations.is_empty() {
        bail!("forbidden dependencies:\n{}", violations.join("\n"));
    }
    Ok(())
}
```

## Navigation

- Up: [Rust](README.md)
- Related: [Architecture](architecture.md) · [Types and errors](types-and-errors.md)
