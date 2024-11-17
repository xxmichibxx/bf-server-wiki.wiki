Experience the thrill of all-out war as you join massive online battles across land, sea, and air in Battlefield 1942, the game that set the standard for first-person shooter realism.

:warning: The official online services are down since 2014 due to the GameSpy shutdown. To get multiplayer and dedicated servers working again, you'll need to install a patch. Grab it here: https://team-simple.org/forum/viewtopic.php?id=10765

# Server

A Battlefield 1942 installation includes a dedicated server (BF1942_w32ded.exe) in the game directory. This server can be started without issues on newer operating systems. By directly launching the 'BF1942_w32ded.exe', the 'ServerSettings.con' file is used as the configuration file. This can be edited manually or using the 'DedicatedServer.exe' utility. There is also a Standalone Server available [here](https://community.pcgamingwiki.com/files/file/1000-battlefield-1942-windows-standalone-server-1619/).

:information_source: You can find the 'ServerSettings.con' file in the following directory within your Battlefield 1942 installation: Mods\bf1942\Settings. Unlike other dedicated servers for Battlefield 2 or Battlefield 2142, multiple profiles are unsupported.

:warning: If the 'ServerSettings.con' file doesn't exist, the dedicated server (BF1942_w32ded.exe) crashes immediately. To recreate the configuration file, use the 'DedicatedServer.exe' utility.


# Ports

For the server to be accessible from the internet, the following ports require forwarding:

<table>
  <thead>
    <tr>
      <th>Port</th>
      <th>Protocol</th>
      <th>Mode</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>14567</td>
      <td>UDP</td>
      <td>LAN/Internet</td>
      <td>Main game port for connecting clients</td>
    </tr>
    <tr>
      <td>14690</td>
      <td>UDP</td>
      <td>Internet</td>
      <td>Additional game port for connecting clients (GameSpy)</td>
    </tr>
    <tr>
      <td>22000</td>
      <td>UDP</td>
      <td>LAN</td>
      <td>Required for server browser announcement</td>
    </tr>
    <tr>
      <td>23000</td>
      <td>UDP</td>
      <td>Internet</td>
      <td>Required for server browser announcement (GameSpy)</td>
    </tr>
  </tbody>
</table>

:warning: If UDP port 23000 (GameSpy) is already in use, the server chooses another port from 23001 to 23009.

:information_source: Is everything correctly patched and your server listed on the new master server list? Check http://bf1942.eu/Servers

# Configration file

<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Values</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>game.serverName</td>
      <td></td>
      <td>Sets the server name.<br>By default this is your computer name.</td>
    </tr>
    <tr>
      <td>game.serverPassword</td>
      <td></td>
      <td>Password required to join.<br>Leave blank if no password is needed.</td>
    </tr>
    <tr>
      <td>game.serverDedicated</td>
      <td>0 (false)<br>1 (true, default)</td>
      <td>Toggles if the server is dedicated.<br>Changing this values makes no difference.</td>
    </tr>
    <tr>
      <td>game.serverInternet</td>
      <td>0 (LAN only)<br>1 (internet only)</td>
      <td>Toggles if the server is in LAN or internet-only mode</td>
    </tr>
    <tr>
      <td>game.serverMaxPlayers</td>
      <td>2 (minimum)<br>128 (maximum)</td>
      <td>Indicates the maximum number of players that can be on the server</td>
    </tr>
    <tr>
      <td>game.serverGameTime</td>
      <td>0 (minimum)<br>120 (maximum)</td>
      <td>Sets the time limit for a round.<br>Set to 0 for no time limit.</td>
    </tr>
    <tr>
      <td>game.serverScoreLimit</td>
      <td>0 (minimum)<br>120 (maximum)</td>
      <td>Sets the score limit for Team-Deathmatch wins.<br>Set to 0 for no score limit.</td>
    </tr>
    <tr>
      <td>game.serverNumberOfRounds</td>
      <td>0 (minimum)<br>10 (maximum)</td>
      <td>Sets the rounds limit for the current map.<br>Set to 0 for unlimited rounds.</td>
    </tr>
    <tr>
      <td>game.setServerWelcomeMessage</td>
      <td>0 "" (disabled)<br>0 "line 1"<br>1 "line 2"<br>2 "line 3"<br>3 "line 4"</td>
      <td>Sets the message that players receive when they connect.<br>Enter your message within the quotation marks. Multiple lines possible.</td>
    </tr>
    <tr>
      <td>game.ServerBandwidthChokeLimit</td>
      <td>0 (disabled)<br>8 (64 Kbps)"<br>16 (128 Kbps)<br>32 (256 Kbps)<br>64 (512 Kbps)<br>128 (1024 Kbps)<br>256 (2048 Kbps)<br>256 (2048 Kbps)<br>512 (8192 Kbps)</td>
      <td>Sets the bandwidth limit for each player.</td>
    </tr>
    <tr>
      <td>game.ServerMaxAllowedConnectionType</td>
      <td>CTModem56Kbps (Modem 56 Kbps)<br>CTCable128Kbps (Cable 128 Kbps)<br>CTCable256Kbps (Cable 256 Kbps)<br>CTLanT1 (LAN 1T)</td>
      <td>Sets the maximum allowed connection type for the server.</td>
    </tr>
    <tr>
      <td>game.serverSpawnTime</td>
      <td>1 (minimum, 1 second)<br>30 (maximum, 30 seconds)</td>
      <td>Sets the respawn time after death.</td>
    </tr>
    <tr>
      <td>game.serverGameStartDelay</td>
      <td>0 (minimum, instantly)<br>100 (maximum, 100 seconds)</td>
      <td>Sets the delay for the game to be started.</td>
    </tr>
    <tr>
      <td>game.serverTicketRatio</td>
      <td>10 (minimum, 10%)<br>100 (default, 100%)<br>1000 (maximum, 1000%)</td>
      <td>Sets the ticket ratio between the two teams.</td>
    </tr>
    <tr>
      <td>game.objectiveAttackerTicketsMod</td>
      <td>100 (default)</td>
      <td>Currently unknown.</td>
    </tr>
    <tr>
      <td>game.serverAlliedTeamRatio</td>
      <td>1 (default)</td>
      <td>Sets the team ratio for the Allied team.</td>
    </tr>
    <tr>
      <td>game.serverAxisTeamRatio</td>
      <td>1 (default)</td>
      <td>Sets the team ratio for the Axis team.</td>
    </tr>
  </tbody>
</table>