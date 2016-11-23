# RenderManager
## RenderManagerOpenGL
RenderManager::PresentEye
	RenderManager::PresentRenderBuffers
		OsvrRenderingPlugin DoRender
		OsvrRenderingPlugin OnRenderEvent

# DistortionMeshBuffer
## ComputeDistortionMesh

# unity
## DisplayControl
```
DisplayControl
    +VRViewers
    +VREyes
        +VrSurface
            +Camera
                +RenderTexture
```
// DisplayController creates VRViewers and VREyes as children. Although VRViewers and VREyes are siblings
// in the scene hierarchy, conceptually VREyes are indeed children of VRViewers. The reason they are siblings
// in the Unity scene is because GetViewerEyePose(...) returns a pose relative to world space, not head space.
//
// In this implementation, we are assuming that there is exactly one viewer and one surface per eye.
```
Update()
	SetupDisplay();
		SetupRenderManager();
        //Set Unity player resolution
        SetResolution();

        //create scene objects 
        CreateHeadAndEyes();
        //create RenderBuffers in RenderManager
        RenderManager.ConstructBuffers();                          
        SetRenderParams();
```
## VrSurface
```
//set the render texture that this camera will render into
//pass the native hardware pointer to the UnityRenderingPlugin for use in RenderManager
public void SetRenderTexture(RenderTexture rt)
{
    RenderToTexture = rt;
    Camera.targetTexture = RenderToTexture;
    RenderTexture.active = RenderToTexture;
    
    //Set the native texture pointer so we can access this texture from the plugin
    Eye.Viewer.DisplayController.RenderManager.SetEyeColorBuffer(RenderToTexture.GetNativeTexturePtr(), (int)Eye.EyeIndex);
}
```