### Q: I miniaturized the app and want Launchy to bring it back - why does it not work?
A: Since the app is published on the Mac App Store, it should follow certain rules. One of those - the app has to be Sandboxed. Which limits its functionality. So until the app is in the Mac App Store, this won't work.

***

### Q: Would be cool to close the highlighted app
A: I agree. But Apple does not allow that:

> Sandboxed applications can’t use this method to terminate other applications. This method returns [false](https://developer.apple.com/documentation/swift/false) when called from a sandboxed application.

[Source](https://developer.apple.com/documentation/appkit/nsrunningapplication/terminate())

***

### Q: Some keys (B, N, M, [, ]) are not working when the trigger shortcut is set to Left CMD + Right CMD.
A: Unfortunately, this is a hardware limitation. Check the discussion [here](https://github.com/iSapozhnik/Launchy-App-Switcher-Launcher/issues/8)

***
