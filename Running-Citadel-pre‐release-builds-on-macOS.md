Apple prevents you from easily running unsigned .app files downloaded from the internet.

To get around this ([based on this article](https://www.idownloadblog.com/2017/04/20/fix-application-from-internet-gatekeeper/#:~:text=if%20you%20wish,on%20multiple%20computers.)), you can run the following command on either the Citadel.app you download or the binary you put into your /Applications/Citadel.app from the .dmg:

```bash
xattr -d com.apple.quarantine /Applications/Citadel.app
```

With that, you should be able to open the app normally.