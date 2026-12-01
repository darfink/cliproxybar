CLIProxyBar 0.4.11 shows the Antigravity Gemini quota again:

- Google now sends the Antigravity Gemini quota only to the Antigravity hub client. CLIProxyBar now identifies itself in the same way as the CLIProxyAPI management site.
- If you hide every quota window that an account reports, its card now says "All quota windows are hidden in Settings". Before, it said "No quota limits returned".

Requires macOS 14 or later and a CLIProxyAPI instance with management access.
OpenCode Go requires a plugin with native generic quota support.
Versions before 0.2.4 need one manual or Homebrew upgrade to get the built-in updater.

This ZIP has an ad hoc signature and no Apple notarization.
To open the app without a block, run `xattr -dr com.apple.quarantine /Applications/CLIProxyBar.app`.
Alternatively, open **System Settings → Privacy & Security**. Then select **Open Anyway**.
