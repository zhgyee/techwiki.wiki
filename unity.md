#MonoBehaviour
A script makes its connection with the internal workings of Unity by implementing a class which derives from the built-in class called MonoBehaviour. You can think of a class as a kind of blueprint for creating a new Component type that can be attached to GameObjects. Each time you *attach a script component to a GameObject*, it creates a new instance of the object defined by the blueprint. The name of the class is taken from the name you supplied when the file was created. The class name and file name must be the same to enable the script component to be attached to a GameObject.
简单说就是绑定到GameObject后，GameObject调用MonoBehaviour的接口

#RequireComponent
The RequireComponent attribute automatically adds required components as dependencies.
加载依赖组件，然后可以通过rb = GetComponent<XXX>();获取组件实例

#WaitForEndOfFrame
Waits until the end of the frame after all cameras and GUI is rendered, just before displaying the frame on screen.
用来做帧同步，比如WaitForEndOfFrame等待一帧结束，然后做后处理，如timewarp/distortion等。

#camera
Usually cameras render directly to screen, but for some effects it is useful to make a camera render into a texture. This is done by creating a *RenderTexture* object and setting it as targetTexture on the camera. The camera will then render into that texture. 
When targetTexture is null, camera renders to screen.

#command buffer
Command buffers hold list of rendering commands ("set render target, draw mesh, ..."). They can be set to execute at various points during camera rendering (see Camera.AddCommandBuffer), light rendering (see Light.AddCommandBuffer) or be executed immediately (see Graphics.ExecuteCommandBuffer).

![](https://docs.unity3d.com/uploads/SL/CameraRenderFlowCmdBuffers.svg)

#osvr render plugin
## script api
```
//*This class is responsible for creating stereo rendering in a scene, and updating viewing parameters
// throughout a scene's lifecycle. 
// The number of viewers, eyes, and surfaces, as well as viewports, projection matrices,and distortion 
// paramerters are obtained from OSVR via ClientKit.
// 
// DisplayController creates VRViewers and VREyes as children. Although VRViewers and VREyes are siblings
// in the scene hierarchy, conceptually VREyes are indeed children of VRViewers. The reason they are siblings
// in the Unity scene is because GetViewerEyePose(...) returns a pose relative to world space, not head space.
//
// In this implementation, we are assuming that there is exactly one viewer and one surface per eye.
//*/
public class DisplayController : MonoBehaviour {
	//Use this for initialization
	void Start() {

	}
	//Update is called once per frame
    void Update()
    {

    }
    void OnPreCull() {

    }
    void OnPreRender();
    void OnPostRender();

}
```
## update render info
```
// Culling determines which objects are visible to the camera. OnPreCull is called just before this process.
// This gets called because we have a camera component, but we disable the camera here so it doesn't render.
// We have the "dummy" camera so existing Unity game code can refer to a MainCamera object.
// We update our viewer and eye transforms here because it is as late as possible before rendering happens.
// OnPreRender is not called because we disable the camera here.
void OnPreCull()
|
V
// The main rendering loop, should be called late in the pipeline, i.e. from OnPreCull
// Set our viewer and eye poses and render to each surface.
void DoRendering()
UpdateEyes();
GL.IssuePluginEvent(DisplayController.RenderManager.GetRenderEventFunction(), OsvrRenderManager.UPDATE_RENDERINFO_EVENT);


```
## rendering
```
// This couroutine is called every frame.
IEnumerator EndOfFrame()
|
V
GL.Viewport(_emptyViewport);
GL.Clear(false, true, Camera.backgroundColor);
GL.IssuePluginEvent(DisplayController.RenderManager.GetRenderEventFunction(), OsvrRenderManager.RENDER_EVENT);
if(DisplayController.showDirectModePreview)
{
    Camera.Render();
}

```
## render plugin event
```
// UnityRenderEvent
// This will be called for GL.IssuePluginEvent script calls; eventID will
// be the integer passed to IssuePluginEvent.
/// @todo does this actually need to be exported? It seems like
/// GetRenderEventFunc returning it would be sufficient...
void UNITY_INTERFACE_API OnRenderEvent(int eventID) {
    switch (eventID) {
    // Call the Render loop
    case kOsvrEventID_Render:
        DoRender();
        break;
    case kOsvrEventID_Shutdown:
        break;
    case kOsvrEventID_Update:
        UpdateRenderInfo();
        break;
    case kOsvrEventID_SetRoomRotationUsingHead:
        SetRoomRotationUsingHead();
        break;
    case kOsvrEventID_ClearRoomToWorldTransform:
        ClearRoomToWorldTransform();
        break;
    default:
        break;
}
|
V
inline void DoRender() {
    // Render into each buffer using the specified information.

    for (int i = 0; i < n; ++i) {
        RenderViewOpenGL(s_renderInfo[i], s_frameBuffer,
                         s_renderBuffers[i].OpenGL->colorBufferName, i);
    }

    // Send the rendered results to the screen
    if (!s_render->PresentRenderBuffers(s_renderBuffers, s_renderInfo)) {
        DebugLog("PresentRenderBuffers() returned false, maybe because "
                 "it was asked to quit");
    }
}

// Render the world from the specified point of view.
inline void RenderViewOpenGL()

```
## render buffer
```
void DisplayController::Update()
{
    // sometimes it takes a few frames to get a DisplayConfig from ClientKit
    // keep trying until we have initialized
    if (!_displayConfigInitialized)
    {
        SetupDisplay();
    }
}
// Get a DisplayConfig object from the server via ClientKit.
// Setup stereo rendering with DisplayConfig data.
void SetupDisplay()
{
    SetupRenderManager();
    //Set Unity player resolution
    SetResolution();

    //create scene objects 
    CreateHeadAndEyes();
    //create RenderBuffers in RenderManager
    if(UseRenderManager && RenderManager != null)
    {
        RenderManager.ConstructBuffers();
    }
    SetRenderParams();
}
//Create and Register RenderBuffers in RenderManager
//Called after RM is created and after Unity RenderTexture's are created and assigned via SetEyeColorBuffer
public int ConstructBuffers()
{
    return ConstructRenderBuffers();
}
//native plugin
OSVR_ReturnCode UNITY_INTERFACE_API ConstructRenderBuffers()
|
V
inline OSVR_ReturnCode ConstructBuffersOpenGL(int eye) {
    glGenFramebuffers(1, &s_frameBuffer);
    glBindFramebuffer(GL_FRAMEBUFFER, s_frameBuffer);
    GLuint leftEyeColorBuffer = 0;
    glGenRenderbuffers(1, &leftEyeColorBuffer);
    osvr::renderkit::RenderBuffer rb;
    rb.OpenGL = new osvr::renderkit::RenderBufferOpenGL;
    rb.OpenGL->colorBufferName = leftEyeColorBuffer;
    s_renderBuffers.push_back(rb);
    // "Bind" the newly created texture : all future texture
    // functions will modify this texture glActiveTexture(GL_TEXTURE0);
    glBindTexture(GL_TEXTURE_2D, leftEyeColorBuffer);

    // Give an empty image to OpenGL ( the last "0" means "empty" )
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB,
                 static_cast<GLsizei>(s_renderInfo[eye].viewport.width),
                 static_cast<GLsizei>(s_renderInfo[eye].viewport.height), 0,
                 GL_RGB, GL_UNSIGNED_BYTE, &leftEyeColorBuffer);
}

```
#texture rendering
```
IEnumerator Start()
{
        SetUnityStreamingAssetsPath(Application.streamingAssetsPath);

        CreateTextureAndPassToPlugin();
        yield return StartCoroutine("CallPluginAtEndOfFrames");
}
|
V
private void CreateTextureAndPassToPlugin()
{
        // Create a texture
        Texture2D tex = new Texture2D(256,256,TextureFormat.ARGB32,false);
        // Set point filtering just so we can see the pixels clearly
        tex.filterMode = FilterMode.Point;
        // Call Apply() so it's actually uploaded to the GPU
        tex.Apply();

        // Set texture onto our matrial
        GetComponent<Renderer>().material.mainTexture = tex;

        // Pass texture pointer to the plugin
#if UNITY_GLES_RENDERER
        SetTextureFromUnity (tex.GetNativeTexturePtr(), tex.width, tex.height);
#else
        SetTextureFromUnity (tex.GetNativeTexturePtr());
#endif
}

```
