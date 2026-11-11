# FAQ

**Does Duck Share need the internet or an account?**
No. It works on the local network only and does not contact any server on its own.

**Does it work with LocalSend?**
Yes. Duck Share speaks the LocalSend protocol and sends to and receives from LocalSend on Windows, macOS, Linux, iOS and Android. Tap to share needs Duck Share on both phones.

**Does the file go over NFC?**
No. The touch only exchanges the address and the security fingerprint, in well under a second. The file goes over Wi-Fi, so the phones can be pulled apart while it transfers.

**Do both phones need to be on the same Wi-Fi for tap to share?**
Yes.

**Does Duck Share need to be open on the receiving phone?**
No. Keep the screen on and unlocked; the tap starts Duck Share in the background.

**Can I tap to share with an iPhone?**
No. Tap to share is Android only. iPhones can still exchange files with Duck Share over the network using LocalSend.

**Which Android version do I need?**
Android 7.0 or newer. The exact NFC antenna position is shown on Android 14 and newer; older versions get an estimate.

**Can a tap send files to a locked phone without asking?**
No. A tap on a locked phone does not wake the app, and requests after such a tap show the normal accept prompt.

**Why do I see a Play Protect warning?**
Duck Share is a new independent app. Tap **More details → Install anyway**. Every release is signed with the same Duck Share key.

**Can I run Duck Share and LocalSend on the same phone?**
They have different package names (`com.duck.daystack` and LocalSend's own), so both can be installed.

**Is there a command line version?**
Yes, `localsend-cli`. See [Command line interface](Command-Line-Interface).

**Is it affiliated with LocalSend?**
No. Duck Share is based on LocalSend and licensed under the Apache License 2.0 like the original, but is not affiliated with or endorsed by the LocalSend project.
