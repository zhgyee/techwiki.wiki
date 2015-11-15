#chromium source
##top-level code
https://www.chromium.org/developers/how-tos/getting-around-the-chrome-source-code
##android webview source tree
### CHROMIUM TREE 
 `external/chromium_org`
### android tree 
```
frameworks/base/core/java/android/webkit/ 
frameworks/webview 
```
 https://docs.google.com/document/d/1a_cUP1dGIlRQFUSic8bhAOxfclj4Xzw-yRDljVk1wB0/edit?pli=1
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

# life of message 
## renderer->browser(set cursor)
```
----RenderProcess-----
RenderWidget::SetCursor
RenderView::SetCursor 
 RenderWidget::Send
 RenderThread::Send
  IPC::SyncChannel
====IPC====
  IPC::ChannelProxy
 ResourceMessageFilter->network/I/O thread
 RenderProcessHost::OnMessageReceived
RenderViewHost::OnMessageReceived
RenderWidgetHost::OnMsgSetCursor
----BrowserProcess----
```
# browser->renderer(mouse event)
```
----Browser----
RenderWidgetHostViewWin::OnMouseEvent
 RenderWidgetHost::ForwardInputEvent
  RenderWidgetHost::Send
   RenderProcessHost::Send
    IPC::ChannelProxy
====IPC====
    IPC::Channel
   RenderView::OnMessageReceived
  RenderWidget::OnMessageReceived
 WebWidgetImpl::HandleInputEvent
WebCore::Widget
----Renderer----
```
# reference
https://www.chromium.org/developers/design-documents