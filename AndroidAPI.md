# wakelock
## wakelock used in chromium
```
@CalledByNative
private void applyBlock(ContentViewCore contentViewCore) {
    assert mKeepScreenOnView == null;
    ViewAndroidDelegate delegate = contentViewCore.getViewAndroidDelegate();
    View anchorView = delegate.acquireAnchorView();
    mKeepScreenOnView = new WeakReference<>(anchorView);
    delegate.setAnchorViewPosition(anchorView, 0, 0, 0, 0);
    anchorView.setKeepScreenOn(true);
}
```