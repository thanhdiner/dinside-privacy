# DinSide Privacy Policy

_Last updated: December 5, 2026 — DinSide 0.6.31_

DinSide brings relevant browser context and user-selected files into supported AI chat services in Chrome's side panel, allowing users to ask questions, summarize, explain, translate, and work with the pages and documents they are browsing.

## Information DinSide processes

DinSide may process the following information only to provide its core functionality:

- **Web history data:** page URLs, page titles, favicons, and information about browser tabs that the user chooses to include as context, including whether a pinned source tab remains open or has navigated to another page.
- **Website content:** visible page text, selected text, page content, screenshots, and other webpage content that the user chooses to include as context.
- **Prompt text and personal communications:** Prompt text entered in a supported AI chat composer is read and prepared when the user sends a message or invokes an extension action, so it can be combined with enabled browser context. User-selected page content and files can include personal communications, such as chat messages or emails.
- **User activity and viewport state:** When viewport context is enabled or requested, DinSide may process the source page's scroll position, selected text, viewport dimensions, visible media playback state and metadata, text or available values from the focused element. These details help the selected AI service understand which part of the page the user is referring to.
- **Clipboard selection data:** Supported Google Docs and document-viewer selection workflows may temporarily read the previous clipboard contents and copy user-selected text when direct selection access is unavailable. Previous clipboard contents are used only to attempt restoration, not as AI context.
- **User-selected file attachments:** file links, filenames, file type metadata and contents selected from webpages, file viewers, Google Drive or supported document applications. These can include documents, code, structured data, images, audio, video and archives. DinSide retrieves originals or prepares supported exports, then passes the selected file to the current AI provider's upload interface. Visiting a page does not automatically upload files.
- **Extension settings:** preferences such as selected AI provider, provider/model preferences, context settings, pinned context, Quick Ask actions, theme preferences, Skills, Favorites and other DinSide configuration. Appearance profiles and imported style presets are saved in local extension settings, and users may export their style preferences to a file on their device. For supported Claude integrations, model, effort and thinking preferences may be stored locally so the selection persists across browser sessions.
- **Chat tab metadata:** when Multiple chat tabs is enabled, DinSide remembers the open tab list, selected providers, custom tab names, provider numbers, tab order, active tab and supported saved conversation URLs locally to reopen them after a panel or extension reload or browser restart.
- **Saved conversation bookmarks:** when a user saves a supported AI conversation from a tab, DinSide stores its provider, conversation URL and optional custom name locally in a separate IndexedDB store within the Chrome profile. These links persist after a chat tab closes; users can search, rename, open or remove them. Bookmarks do not contain conversation transcripts, unsent drafts or attachment bytes. Opening a saved link uses the chosen AI provider, which controls login, access and retention.
- **Conversation transfer history:** when the user opens Transfer conversation, DinSide captures conversation text, user/assistant roles, context notes, code, links and attachment references from the source AI page. It saves canonical transcripts, source-message identifiers, fingerprints and prepared transfer text locally so later transfers can preserve earlier context. Full history and Recent modes may scroll the source page to load additional messages. Original attachment bytes are not included in a transfer.
- **Provider session information (authentication information):** for Xiaomi MiMo Studio, DinSide may read and mirror the non-HttpOnly `xiaomichatbot_ph` cookie for `aistudio.xiaomimimo.com` into the Chrome partition used by the embedded MiMo page. This lets the side-panel iframe recognize the same provider session as a normal MiMo tab. For ChatGPT, DinSide may read and mirror the non-HttpOnly `oai-did`, `__Secure-oai-is` and `_account` client-state cookies from `chatgpt.com` into the extension's embedded partition. It removes an obsolete non-HttpOnly `oai-client-session-epoch` mirror from that partition when present. This helps the embedded page recognize the current provider session. Native-tab cookies are not modified, and HttpOnly authentication cookies are not copied or modified by this helper. For Z.ai, DinSide may detect when the provider's local sign-in token changes so it can refresh the embedded provider after sign-in; DinSide does not copy, persist or transmit that Z.ai token. The MiMo session helper does not intentionally read or copy HttpOnly cookies, passwords or unrelated authentication cookies; the separate viewport workflow is described below.

## How information is used

DinSide uses this information only to provide browser context to the AI service selected by the user, support user-requested page, viewport, selection, screenshot, pinned-page, open-tab, Smart Context and Quick Ask workflows, retrieve and attach selected files, maintain supported provider sessions inside the side panel, and remember extension preferences.

DinSide does **not** use this information for advertising, profiling, creditworthiness, or unrelated purposes.

## Prompt and viewport context

DinSide combines the user's prompt with the context enabled or selected for that action and delivers the resulting prompt to the selected AI service. Prompt text and selected communications are subject to that service's policies. DinSide does not operate its own server for storing this content.

DinSide keeps short lists of random identifiers and SHA-256 hashes for recent prompts it detects as sent in ChatGPT. It keeps the lists in side-panel memory and shares them with the embedded ChatGPT frames to identify stale prompts that ChatGPT restores in a new conversation. DinSide waits for the native editor to load and can clear a recognized stale draft without submitting it. The comparison lists contain only identifiers and hashes, are not written to extension storage, and are discarded when the side-panel document closes. The embedded ChatGPT bridge also temporarily associates a prepared prompt identifier with its conversation so a send in progress can be cancelled if the user switches chats. If ChatGPT restores the unsent prepared prompt in the same conversation, DinSide can remove its generated context and leave the user’s original text in the editor.

The original DinSide 0.6.19 ZIP can include focused password-field values in viewport context. Since DinSide 0.6.20, the extension has shipped filtering for recognized password inputs, revealed-password fields identified by autocomplete, and one-time-code fields before their focused values or text are read, including inside accessible open shadow roots. It also rejects sensitive records from older viewport responses and prompt formatting where identifying metadata is available. This does not retroactively remove prior captured content and cannot detect secrets displayed as ordinary webpage text, custom controls without identifying metadata, selected text, or screenshot pixels. Other focused form values can still be included. Turn off page context on sensitive pages.

When **Settings → Context → Viewport image** is explicitly enabled, and page context is on, DinSide may capture the currently visible webpage as an image on the first prompt of a chat and after detected viewport changes. On pages without accessible viewport text, it can compare successive images to avoid unnecessary repeat uploads. This option is off by default, saved locally, and not cloud-synced. A captured image can contain visible personal information, rendered passwords or sensitive pixels; focused-field text filtering does not redact images. When an image is required, DinSide uploads it using the selected provider's native attachment flow before sending that prompt; a failed capture or upload preserves the unsent draft. Provider limits and retention apply. Full-size viewport images are not saved to DinSide transfer history or local attachment storage; temporary comparison data is kept in memory. Some providers cannot accept this attachment type.

## Clipboard selection workflows

When Selected text context is enabled, supported Google Docs and document viewers may use a selection-copy workflow to obtain text selected by the user. DinSide may temporarily snapshot the previous clipboard contents and attempts to restore them after the copy operation. It does not continuously monitor the clipboard or use the previous clipboard contents as AI context. Restoration may be incomplete or fail because of browser permissions or source-application behavior. Explicit copy actions, such as copying support information, also write to the clipboard.

## Selected files and document exports

With **Select on page**, the user explicitly chooses text, images or files from a page in one picking session, including mixed selections in click order. Up to three eligible image/file selections can be processed concurrently; actual provider upload processing and completion order may vary. Choosing content does not automatically send a chat message. Eligible PNG attachments may be losslessly recompressed locally before upload without changing pixels or resolution.

Users can also drag desktop files, webpage images, selected text or links into an embedded chat. Native provider drop handling keeps priority; DinSide supplies a fallback where the provider does not handle the drop. File/image fallback starts retrieval and upload after the trusted drop, and can use the browser's existing source-site credentials to retrieve an image URL. Dropped text is inserted as plain text while preserving the existing draft; supplied HTML is not executed. DinSide does not click Send for a drop. Upload availability, accepted formats and retention remain subject to the selected provider. Files and loaded image bytes are processed in memory, not saved as local attachment copies by DinSide.

For recognized file links or file cards dragged from the current webpage, DinSide temporarily holds the selected item's URL, filename, source tab/window and page URL in memory. An opaque drag token expires after three minutes and can be claimed once by the panel in the same window. File contents are retrieved only after the item is dropped into a chat, using the same download/export mechanisms as Select file. Temporary tokens and source-control markers are released after completion, cancellation or expiry. Browser-supplied image files are used directly when available, including images with blob URLs.

Retrieval starts after a file is selected and reaches its turn in the attachment queue. Source requests use the access already available in the user's browser and may include the browser's existing source-site credentials. DinSide does not request new Drive OAuth access for these exports. Where needed, it invokes the selected website's Download/Export control and captures the resulting file URL or data temporarily. This includes download buttons on selected file cards without direct download links. Before handing the file to the provider, DinSide checks that the embedded chat is still at the intended conversation URL. That website may also perform its normal download or export actions.

Supported Google files may be exported as Word, Excel, PowerPoint, PDF, MP4, JPEG, project JSON or KML. Colab notebooks and saved AI Studio prompts retain their source data, including notebook outputs or saved prompt settings and inputs; DinSide does not execute cells or run prompts. Downloadable Gem, Conversation and layout data may be converted to JSON retaining readable text, settings and unknown configuration fields, or retained as HTML when provided as an explicit download.

Forms and Sites PDF exports may open temporary inactive browser tabs and retrieve images or backgrounds referenced by the selected document. Forms exports include printed questions, sections, options and images, clear answer controls and do not fetch form responses. Sites exports include the selected site's editor page tree, including pages hidden from navigation. Embedded videos and documents become references rather than separately downloaded files. Rendering libraries and fonts are packaged with the extension; no remote PDF rendering service is used. Source websites can record these requests, and temporary tabs may leave ordinary browser history entries.

PDF viewport context is separate from a whole-file attachment. It reads visible text exposed by an accessible viewer and does not attach screenshots, perform OCR or download the whole PDF through that viewport workflow. An original PDF selected for attachment retains its full file contents, including scanned page images.

## Conversation transfers

Transfer conversation is free and unlimited in 0.6.31 and requires no DinSide account. Opening its preview captures and saves source history locally without sending a provider message. Users can choose loaded, full or recent history, select individual messages and edit the prepared text. Confirming Continue & send opens a destination, replaces its restored draft and pending attachments, fills the reviewed context and clicks the provider's Send control. NotebookLM may create a notebook and Muse may create a side chat. The source conversation and its draft are preserved. **Manual** transfer fills the reviewed text into the destination's draft without clicking Send, allowing the user to choose a model and send it manually. Original files and images must be attached separately. Users may also export selected conversation content as Markdown, CSV, JSON, TXT, PNG or PDF files downloaded to their device. Those exports are not automatically sent to an AI provider or DinSide cloud service.

In 0.6.31, transfer previews default to **Exclude** for recognized DinSide-generated context blocks and transfer guidance, while **Include** restores them before sending or exporting. Large transfers may omit whole older messages to fit provider limits; omitted counts are displayed for review. Partial history scans remain marked as partial; detached snapshots may be saved as separate local branches without overwriting the original conversation.

Captured conversations can contain personal or sensitive information. The selected destination provider processes confirmed transfers under its own policies. Clear local history in the transfer preview deletes DinSide's captured transfer records; it does not delete source or destination conversations held by AI providers.

## Embedded AI services

DinSide displays the selected AI provider's remote web application in webpage iframes. Those services load their own remotely hosted scripts and handle provider sign-in, conversations and responses under their own terms. For Claude, a packaged MAIN-world helper imports module resources already referenced by the Claude page inside its iframe to restore the provider's native sidebar and layout. These modules run in the provider webpage rather than extension documents or the service worker, without direct access to Chrome extension APIs. Packaged provider bridges communicate with the side panel through validated message boundaries.

## Data sharing

DinSide does not sell user data.

When the user chooses to send context to an AI provider, the selected context may be transmitted to or inserted into the AI service selected by the user. Those services process information according to their own privacy policies and terms.

Selecting a file starts upload to the current AI provider as soon as its queued transfer runs. The provider can receive and process the file before a chat message is sent. File selection alone does not submit a chat message; the separate Continue & send action submits a conversation transfer after user confirmation. Removing an attachment or cancelling a transfer cannot undo data the provider has already received, and retention is governed by that provider.

For supported embedded provider experiences, DinSide may interact directly with that provider's website in the user's browser. DinSide does not transfer the MiMo session identifier or ChatGPT client-state cookies described above to DinSide-operated servers; they are mirrored within Chrome cookie storage for their respective provider domains and the extension's embedded partition.

DinSide does not transfer user data to third parties except as necessary to provide the functionality explicitly requested by the user.

## Data storage

Conversation transfer records are stored in extension-origin IndexedDB until the user clears local transfer history or removes the extension's data. Capturing a transcript saves message text and attachment references, not original attachment bytes. This record is separate from the chat-tab metadata below and does not expire automatically.

DinSide stores extension settings, preferences and pinned context in the browser's local extension storage. Saved pins can include captured text, page titles, URLs, favicon URLs and pin metadata, including a pinned viewport's scroll position. Keep chat on reopen may separately save a supported conversation URL.

Clipboard snapshots used for selection restoration are held temporarily in memory. Previous clipboard contents are not saved to extension storage or added to AI context.

Chat tab metadata is stored in the browser's local extension storage. Restoring a tab opens its provider's normal web page; the active tab loads first and other restored pages usually load when selected, or when the user explicitly chooses Wake all to load sleeping chats in the background. DinSide does not include message contents, unsent prompt drafts, attachment bytes or temporary chat context in this saved tab list. Recovery of saved conversations depends on the provider; temporary chats and unsent work are not recovered by tab metadata. The last saved tab set is shared across DinSide panels in the browser profile.

The Reload AI chat action reopens the current conversation when a supported URL is available.

Saved conversation bookmarks are separate from chat-tab restore metadata and from locally captured transfer transcripts. Removing a bookmark removes the saved link from DinSide, not the conversation stored by its AI provider.

Attachment bytes, generated PDFs and temporary download-capture data are processed in memory rather than saved to extension storage. DinSide releases its temporary capture hooks and closes owned export tabs after completion, failure or cancellation. Normal browser caching, source-site download behavior and the selected AI provider's storage still apply.

Release 0.6.31 keeps DinSide sign-in, paid-plan controls, checkout and cloud sync disabled and does not contact DinSide account, quota, billing or sync services. It does not upload browser context or transfer history to a DinSide cloud service. Earlier development builds may have saved an account session, cloud consent, local recovery history or remote sync copies; disabling these features preserves existing records rather than deleting them. Provider websites continue to operate their own login and data storage.

## User control

Users control what context is included. Depending on the feature used, users can choose whether to include full-page or Smart Context content, viewport content, selected text, screenshots, pinned context, open browser tabs or file attachments. Users can remove, clear or change context before sending a message and use the AI provider's own controls to remove attachments.

Closing a chat tab removes its entry from the locally saved tab list. Disabling Multiple chat tabs clears the saved list and keeps only the active live frame. This tab restoration is separate from Keep chat on reopen, which controls the existing single-chat workflow.

Users can finish file selection while already selected files continue attaching, or cancel active and queued transfers using the attachment notification. DinSide stops its transfer and attempts to remove the newly handed-off attachment when the provider exposes a remove control. Cancellation does not reverse completed provider uploads or stop arbitrary export work already started by the source website. Owned export tabs are closed, but browser history and external retention are not erased by cancellation.

## Permissions

Version 0.6.31 does not request the identity permission because DinSide account sign-in is disabled. AI provider sign-in continues through the provider's own website.

DinSide requests Chrome permissions only to provide its browser-context, side-panel and supported AI-provider integration features. These permissions may include access to the active tab, browser tabs and favicons, local storage, scripting, the clipboard, browsing data (limited to Perplexity service-worker cleanup), cookies, the side panel, supported AI-provider hosts, and network/declarative rules required for supported provider integrations.

DinSide uses activeTab for temporary access following user interaction, scripting for packaged context, selection, export and provider-integration helpers, and tabs to identify source pages, show open-tab information and manage owned temporary export tabs. The favicon permission provides Chrome's favicon endpoint for source-page icons. Favicon URLs may be retained locally with pins. The storage permission saves settings, pinned context and supported chat metadata.

DinSide uses host access to read context from webpages the user chooses to work with, retrieve selected files and exports, and enable supported AI services inside the side panel. Broad webpage access is required because users may request context or files from websites they browse rather than from a fixed list of sites.

Clipboard access supports the selection-copy and explicit copy workflows described above. Browsing-data access is used for targeted removal of Perplexity service-worker registrations for `perplexity.ai` and `www.perplexity.ai` while preparing its embedded side-panel view. This does not clear general browsing history, cookies or unrelated sites' data. The cookies permission supports the MiMo and ChatGPT embedded-session behavior described above; Z.ai sign-in completion detection does not use the Chrome cookies permission. Packaged network/declarative rules support embedded AI-provider integrations. DinSide does not use these permissions for unrelated monitoring, advertising or collection of browsing activity.

## Security and Limited Use

DinSide limits access to user data to what is necessary for its disclosed user-facing features and uses secure HTTPS provider origins for transmitted content. DinSide's use and transfer of information received from Chrome extension APIs and supported provider pages adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Children's privacy

DinSide is not specifically directed to children under 13 and does not knowingly collect personal information from children.

## Changes to this policy

This Privacy Policy may be updated when DinSide's features or data practices change. The latest version will always be published at this page.

## Contact

For privacy-related questions, please use the support contact provided on DinSide's Chrome Web Store listing.
