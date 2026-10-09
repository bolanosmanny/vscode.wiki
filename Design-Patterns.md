# Design Patterns

Project: Visual Studio Code fork. The three existing patterns below are identified in the code as it stood before this assignment. The new pattern and the GRASP change are separate edits.

## 1. Three GoF patterns already in the project

### Strategy: search providers selected by resource scheme

**Roles.** `SearchService` is the context and selects a registered provider for the query type and URI scheme. `ISearchResultProvider` is the strategy interface. `LocalFileSearchWorkerClient` handles local file searches in the web workbench; `RemoteSearchProvider` forwards extension-provided searches across the extension host boundary. The latter is a private class in `mainThreadSearch.ts`.

```mermaid
classDiagram
    class SearchService {
        -textSearchProviders: Map~string, ISearchResultProvider~
        +registerSearchResultProvider(scheme: string, type: SearchProviderType, provider: ISearchResultProvider) IDisposable
        +textSearch(query: ITextQuery, token?: CancellationToken, onProgress?: Function) Promise~ISearchComplete~
    }
    class ISearchResultProvider {
        <<interface>>
        +textSearch(query: ITextQuery, onProgress?: Function, token?: CancellationToken) Promise~ISearchComplete~
        +fileSearch(query: IFileQuery, token?: CancellationToken) Promise~ISearchComplete~
    }
    class LocalFileSearchWorkerClient {
        +textSearch(query: ITextQuery, onProgress?: Function, token?: CancellationToken) Promise~ISearchComplete~
        +fileSearch(query: IFileQuery, token?: CancellationToken) Promise~ISearchComplete~
    }
    class RemoteSearchProvider {
        +textSearch(query: ITextQuery, onProgress?: Function, token?: CancellationToken) Promise~ISearchComplete~
        +fileSearch(query: IFileQuery, token?: CancellationToken) Promise~ISearchComplete~
    }
    SearchService --> ISearchResultProvider : selects by scheme
    ISearchResultProvider <|.. LocalFileSearchWorkerClient
    ISearchResultProvider <|.. RemoteSearchProvider
```

Diagram source: [`docs/design-patterns-strategy.mmd`](https://github.com/bolanosmanny/vscode/blob/main/docs/design-patterns-strategy.mmd). The source diagram also includes registration and cache method signatures.

```typescript
// SearchService, excerpts from registration and searchWithProviders
private readonly textSearchProviders = new Map<string, ISearchResultProvider>();
// registerSearchResultProvider selects a map for the query type:
list.set(scheme, provider);

// searchWithProviders selects a provider for each scheme:
let provider = this.getSearchProvider(query.type).get(scheme);
// The code waits for a provider if one has not registered yet.
return provider.textSearch(<ITextQuery>oneSchemeQuery, onProviderProgress, token);
```

**Why it matters here.** Search works over local files and extension-supplied schemes. The service can route a query to either implementation using the same `textSearch`/`fileSearch` contract. Without this boundary, `SearchService` would need direct knowledge of web workers, extension host RPC, and every future search backend. See [`searchService.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/services/search/common/searchService.ts), [`search.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/services/search/common/search.ts), [`browser/searchService.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/services/search/browser/searchService.ts), and [`mainThreadSearch.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/api/browser/mainThreadSearch.ts).

### Adapter: old text search providers used through the new API

**Roles.** `ExtHostSearch` is the client and stores `TextSearchProvider2` instances. `TextSearchProvider2` is the target interface. `OldTextSearchProviderConverter` is the adapter. The older `TextSearchProvider` interface is the adaptee contract implemented by extensions using the old API.

```mermaid
classDiagram
    class ExtHostSearch {
        -_textSearchProvider: Map~number, TextSearchProvider2~
        +registerTextSearchProviderOld(scheme: string, provider: TextSearchProvider) IDisposable
    }
    class TextSearchProvider2 {
        <<interface>>
        +provideTextSearchResults(query: TextSearchQuery2, options: TextSearchProviderOptions, progress: IProgress~TextSearchResult2~, token: CancellationToken) ProviderResult~TextSearchComplete2~
    }
    class OldTextSearchProviderConverter {
        -provider: TextSearchProvider
        +provideTextSearchResults(query: TextSearchQuery2, options: TextSearchProviderOptions, progress: IProgress~TextSearchResult2~, token: CancellationToken) ProviderResult~TextSearchComplete2~
    }
    class TextSearchProvider {
        <<interface>>
        +provideTextSearchResults(query: TextSearchQuery, options: TextSearchOptions, progress: IProgress~TextSearchResult~, token: CancellationToken) ProviderResult~TextSearchComplete~
    }
    ExtHostSearch --> TextSearchProvider2 : stores by handle
    TextSearchProvider2 <|.. OldTextSearchProviderConverter
    OldTextSearchProviderConverter --> TextSearchProvider : converts calls and results
```

Diagram source: [`docs/design-patterns-adapter.mmd`](https://github.com/bolanosmanny/vscode/blob/main/docs/design-patterns-adapter.mmd).

```typescript
// ExtHostSearch.registerTextSearchProviderOld, abridged
this._textSearchProvider.set(handle, new OldTextSearchProviderConverter(provider));

// OldTextSearchProviderConverter.provideTextSearchResults, abridged
const progressShim = (oldResult: TextSearchResult) => {
    if (!validateProviderResult(oldResult)) {
        return;
    }
    progress.report(oldToNewTextSearchResult(oldResult));
};
return coalesce(await Promise.all(
    newToOldTextProviderOptions(options).map(
        o => this.provider.provideTextSearchResults(query, o, { report: (e) => progressShim(e) }, token))));
```

**Why it matters here.** VS Code can accept extensions written for the older text search API while its extension host uses the newer `TextSearchProvider2` shape. Without the converter, old providers would need to be rewritten or the extension host would maintain separate execution paths for both versions. See [`extHostSearch.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/api/common/extHostSearch.ts), [`searchExtConversionTypes.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/services/search/common/searchExtConversionTypes.ts), and [`searchExtTypes.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/services/search/common/searchExtTypes.ts).

### Observer: search results notify the model and view

**Roles.** `SearchResultImpl` is the first subject, exposing `onChange`; `SearchModelImpl` observes it and republishes changes through `onSearchResultChanged`. `SearchView` observes the model and updates the results UI. The events use `PauseableEmitter<IChangeEvent>` so batches can be merged.

```mermaid
classDiagram
    class SearchResultImpl {
        -_onChange: PauseableEmitter~IChangeEvent~
        +onChange: Event~IChangeEvent~
        +add(allRaw: IFileMatch[], searchInstanceID: string, ai: boolean, silent?: boolean) void
    }
    class SearchModelImpl {
        -_onSearchResultChanged: PauseableEmitter~IChangeEvent~
        +onSearchResultChanged: Event~IChangeEvent~
        +search(query: ITextQuery, onProgress?: Function, callerToken?: CancellationToken) object
    }
    class SearchView {
        -_onSearchResultChangedDisposable: IDisposable
        -onSearchResultsChanged(event?: IChangeEvent) Promise~void~
    }
    SearchResultImpl --> SearchModelImpl : onChange subscription
    SearchModelImpl --> SearchView : onSearchResultChanged subscription
```

Diagram source: [`docs/design-patterns-observer.mmd`](https://github.com/bolanosmanny/vscode/blob/main/docs/design-patterns-observer.mmd).

```typescript
// SearchModelImpl constructor
this._register(this._searchResult.onChange(e => this._onSearchResultChanged.fire(e)));

// SearchView
this._onSearchResultChangedDisposable = this._register(
    this.viewModel.onSearchResultChanged(async event => await this.onSearchResultsChanged(event))
);
```

**Why it matters here.** File matches arrive over time, and replacing or removing matches also changes the tree. The model can publish those changes without knowing which Search view is displaying it. Without the event chain, result mutation code would have to call UI refresh methods directly and account for views being recreated or disposed. See [`searchResult.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/contrib/search/browser/searchTreeModel/searchResult.ts), [`searchModel.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/contrib/search/browser/searchTreeModel/searchModel.ts), and [`searchView.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/contrib/search/browser/searchView.ts).

## 2. Missing pattern: Template Method in Git quick diff

Before this change, `GitQuickDiffProvider` and `StagedResourceQuickDiffProvider` each implemented `provideOriginalResource` from start to finish. Both checked the file URI scheme, rejected symbolic links, created a `.git` URI, and logged the result. The checks lived in two copies of the algorithm, so a new shared exclusion or a change to URI creation had to be made twice. The providers also have necessary differences: working tree changes compare against the index (`''`), while staged changes compare against `HEAD`; their eligibility rules differ.

Template Method supplies a common `provideOriginalResource` sequence and leaves the varying steps in protected hooks. This restores **GRASP High Cohesion**: the common workflow has one owner, while each concrete provider owns its Git-specific eligibility and reference choice. It also reduces the risk of inconsistent behavior when the common quick diff workflow changes.

## 3. Pattern implementation: before and after

**Before (two separate methods, excerpt):**

```typescript
// GitQuickDiffProvider
async provideOriginalResource(uri: Uri): Promise<Uri | undefined> {
    if (uri.scheme !== 'file') { return undefined; }
    // Working tree checks and workspace.fs.stat(uri) ...
    return toGitUri(uri, '', { replaceFileExtension: true });
}

// StagedResourceQuickDiffProvider
async provideOriginalResource(uri: Uri): Promise<Uri | undefined> {
    if (uri.scheme !== 'file') { return undefined; }
    // Staged checks and workspace.fs.stat(uri) ...
    return toGitUri(uri, 'HEAD', { replaceFileExtension: true });
}
```

**After (shared workflow and hooks, excerpt):**

```typescript
abstract class AbstractGitQuickDiffProvider implements QuickDiffProvider {
    async provideOriginalResource(uri: Uri): Promise<Uri | undefined> {
        if (uri.scheme !== 'file' || !this.isCandidate(uri)) { return undefined; }
        const stat = await workspace.fs.stat(uri);
        if ((stat.type & FileType.SymbolicLink) !== 0 || !await this.isEligible(uri)) { return undefined; }
        return toGitUri(uri, this.originalRef, { replaceFileExtension: true });
    }
    protected abstract isCandidate(uri: Uri): boolean;
    protected abstract isEligible(uri: Uri): Promise<boolean> | boolean;
    protected abstract get originalRef(): string;
}

class GitQuickDiffProvider extends AbstractGitQuickDiffProvider { /* working tree hooks */ }
class StagedResourceQuickDiffProvider extends AbstractGitQuickDiffProvider { /* index hooks */ }
```

The full implementation preserves each provider's check order and logging in [`quickDiffProvider.ts`](https://github.com/bolanosmanny/vscode/blob/main/extensions/git/src/quickDiffProvider.ts). A shared check or URI conversion now changes once; adding another Git quick diff variant requires only its eligibility and reference hooks.

```mermaid
classDiagram
    class QuickDiffProvider {
        <<interface>>
        +provideOriginalResource(uri: Uri, token: CancellationToken) ProviderResult~Uri~
    }
    class AbstractGitQuickDiffProvider {
        +provideOriginalResource(uri: Uri) Promise~Uri or undefined~
        #isCandidate(uri: Uri) boolean
        #isEligible(uri: Uri) Promise~boolean~ or boolean
        #originalRef: string
    }
    class GitQuickDiffProvider {
        #isCandidate(uri: Uri) boolean
        #isEligible(uri: Uri) Promise~boolean~
        #originalRef: string
    }
    class StagedResourceQuickDiffProvider {
        #isCandidate(uri: Uri) boolean
        #isEligible(uri: Uri) boolean
        #originalRef: string
    }
    QuickDiffProvider <|.. AbstractGitQuickDiffProvider
    AbstractGitQuickDiffProvider <|-- GitQuickDiffProvider
    AbstractGitQuickDiffProvider <|-- StagedResourceQuickDiffProvider
```

Diagram source: [`docs/design-patterns-template-method.mmd`](https://github.com/bolanosmanny/vscode/blob/main/docs/design-patterns-template-method.mmd).

**Planned separate commit:** `A8: Apply Template Method to GitQuickDiffProvider` (not committed in this draft).

## 4. Separate GRASP refactoring: Information Expert

Previously, `SearchView` traversed `ISCMService.repositories`, provider groups, and resources to decide whether changed files exist and to collect their URIs for a changed-files search. `SCMService` now exposes `hasChangedFiles(): boolean` and `getChangedFileUris(): URI[]`; `SearchView` calls those methods. SCM owns the data and the calculation, so Search no longer knows the provider-group-resource layout for this feature. This applies **GRASP Information Expert** and reduces the Search-to-SCM data coupling identified in the earlier architecture page.

```typescript
// Before, in SearchView
changedFileUris = [...this.scmService.repositories]
    .flatMap(repository => repository.provider.groups)
    .flatMap(group => group.resources)
    .map(resource => resource.sourceUri);

// After, in SearchView
const changedFileUris = onlySearchInChangedFiles ? this.scmService.getChangedFileUris() : undefined;
```

The implementation is in [`scm.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/contrib/scm/common/scm.ts), [`scmService.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/contrib/scm/common/scmService.ts), and [`searchView.ts`](https://github.com/bolanosmanny/vscode/blob/main/src/vs/workbench/contrib/search/browser/searchView.ts).

**Planned separate commit:** `A8-GRASP: Refactor SearchView to apply Information Expert` (not committed in this draft).

## 5. GoF and GRASP

GRASP helps decide which class should hold a responsibility; GoF patterns provide reusable structures for common design problems. In Git quick diff, High Cohesion points to one owner for the shared URI checking and conversion workflow, and Template Method gives that owner a concrete design while each provider keeps its own Git-specific rules. In the separate Search change, Information Expert puts changed-file calculations in `SCMService`; no GoF pattern is needed for that small responsibility move.

## 6. Two-minute class demonstration

Show the Strategy diagram and explain that local web-worker search and extension-host search share `ISearchResultProvider`, so `SearchService` can select by scheme. Then open the `A8` quick diff commit diff and point to `AbstractGitQuickDiffProvider.provideOriginalResource` plus one hook in each subclass. Close with: “A shared quick diff check now changes in one place.” The GRASP refactoring should be shown as its own `A8-GRASP` commit if there is time.

## Validation and submission notes

The Git extension TypeScript check (`tsc --project extensions/git/tsconfig.json --noEmit --skipLibCheck`) and the normal `npm run gulp compile-extension:git` build passed. The local `node_modules` tree initially had an older Copilot SDK; installing the version pinned by the lockfile let the extension build run. The full `npm run typecheck-client` now reports three errors in untouched Sinon test files (`fontMeasurements.test.ts`, `mcpSamplingLog.test.ts`, and `terminalStickyScrollOverlay.test.ts`); it reports none in the Search or SCM files changed here. `git diff --check` also passed.

After review, copy this page to the GitHub wiki page **Design Patterns**, make the two commits separately with the messages above, and submit the wiki page link and both commit links on OAKS. This draft contains no commit URLs because neither commit has been made.
