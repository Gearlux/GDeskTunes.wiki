> GDeskTunes crashes when quitting.

This issue is related to the Flash Player.
If you find a Flash Player version which does not have this issue, please report.

For the meantime, you can disable the crash reporting with

 `launchctl unload -w /System/Library/LaunchAgents/com.apple.ReportCrash.plist`

Warning: This will disable crash reporting for all applications.
