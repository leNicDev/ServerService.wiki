`GET /stats/playercount/current`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Returns the amount of players that are currently online.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Permission:** stats.playercount.current  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Example Response:** `{ "currentPlayerCount": 6 }`

---

`GET /stats/playercount/max`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Returns the maximum amount of players that can be on the server.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Permission:** stats.playercount.max  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Example Response:** `{ "maxPlayerCount": 20 }`

---

`GET /stats/motd/plain`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Returns the current MOTD of the server without colors.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Permission:** stats.playercount.stats.motd.plain  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Example Response:** `{ "motd": "Hello World" }`

---

`GET /stats/motd/minecraft`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Returns the current MOTD of the server with Minecraft color codes (§).  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Permission:** stats.playercount.stats.motd.minecraft  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Example Response:** `{ "motd": "§cHello §eWorld" }`

---

`GET /cmd/execute/console`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Description:** Executes a command using the ConsoleSender.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Permission:** cmd.execute.console  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Example Response:** `{ "success": true }` or `{ "success": false }`