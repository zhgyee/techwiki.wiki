#multi-process architecture
https://www.chromium.org/developers/design-documents/multi-process-architecture
* browser  runs the UI and manages tab and plugin processes
 * RenderProcessHost
 * RenderViewHost
 * ResouceDispatcherHost
* renderers, the tab-specific processesuse the WebKit open-source layout engine for interpreting and laying out HTML.
 * RenderProcess
 * RenderView
 * ResourceDispatcher
 * webkit

#reference
https://www.chromium.org/developers/design-documents