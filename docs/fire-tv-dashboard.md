# Fire TV media dashboard

The project makes a home media setup easier to use from the TV remote. The custom dashboard puts YouTube, Jellyfin, and other frequently used apps in a short grid. Jellyfin serves as the playback client for a home library and an ErsatzTV channel lineup.

## Implementation

I installed and configured an open-source Fire TV launcher with Android Debug Bridge (ADB) and PowerShell. I customized the grid, kept the apps’ original artwork, and used the launcher’s stock-home action to preserve access to the original Fire TV interface.

The first stock-home shortcut was an oversized banner. I used Android’s package manager to identify the stock launcher’s activity, then exposed it as a normal grid tile and placed it below the media apps. The stock interface also has a shortcut back to the custom dashboard.

## Troubleshooting and outcome

ADB initially reached the device but returned an authorization error. I restored the Windows tooling, reconnected, and approved the debugging prompt on the TV.

The remote’s Home button sometimes displayed the stock launcher before the redirect completed. Android activity logs showed both delayed handoffs and attempts that stayed on the stock screen. I tested a separate redirect utility, then removed it when its double-press and long-press shortcuts proved inconsistent. The final setup uses the original launcher’s redirect and direct navigation shortcuts in both directions.

The final layout is in daily use. I’ll continue monitoring startup, single-press Home from a streaming app, and return from idle.


## Playback checks after server maintenance

Four virtual channels played in earlier Fire TV tests. After the December server upgrade, the remaining client test covers guide visibility and playback across the five-channel lineup. I track that separately from launcher behavior and server health. [Maintenance results](maintenance-and-recovery.md)
