# For Exmaple on Main class
Get into MingameAPI
```
minigameAPI = MinigameAPI.getInstance();
```
Main Feature of MingameAPI
## ConfigManager Class
for Creating a YAML file 

Constructor Configmanager(Javaplugin plugin) รับค่าตัวปลั๊กอิน
* Get Instance
```
configManager = new ConfigManager(this);
```
* Usage
```
configManager = new ConfigManager(this);
configManager.setupConfig("testconfig.yml"); //สร้าง config ชื่อ testconfig.yml
```
* Get Config
```
public FileConfiguration config = configManager.getConfig();
```
## ArenaManager class

Constructor ArenaManager(Javaplugin plugin , ConfigManager configManager)
* Get Instance
```
arenaManager = new ArenaManager(this,configManager);
```
## GameLobbyManager class

Constructor GameLobbyManager(Javaplugin plugin , ConfigManager configManager)
* Get Instance
```
gameLobbyManager = new GameLobbyManager(this,configManager);
``` 
## TeamManager class

Constructor TeamManager(Javaplugin plugin , ConfigManager configManager,ArenaManager arenaManager)
* Get Instance
```
teamManager = new TeamManager(this,configManager,arenaManager);
```
## LobbyManager Class

Constructor LobbyManager(Javaplugin plugin , ConfigManager configManager,Game game,ArenaManager arenaManager)
* Get Instance
```
lobbyManager = new LobbyManager(this,configManager,game,arenaManager);
```
## Game Class
คลาสนี้จะเป็นการใช้ Implement เข้าไปแทน เพื่อประกาศว่าคลาสนี้เป็นมินิเกมส์ ยกตัวอย่างมินิเกท Paintball หลัง Implement จะมี method หลักๆมาให้ สามตัว นั่นก็คือ start(),stop(),reset()

* Example
```
public class PaintballGame implements Game {

    private Arena arena;

    public PaintballGame(Arena arena){
        this.arena = arena;
    }

    @Override
    public void start() {
        arena.setState(GameState.LIVE);
        arena.sendMessage(ChatColor.GREEN + " Game is starting!!");
    }

    @Override
    public void stop() {

        arena.reset(true);

    }

    @Override
    public void reset() {

        arena.reset(true);

    }
}
```
## SpectatorManagerClass

Constructor SpectatorManager(ConfigManager configManager)
* Get Instance
```
spectatorManager = new SpectatorManager(configManager);
```
* Example Use Spectator Command
```
package com.artyz.paintball.Command;

import com.artyz.minigameapi.Command.Command;
import com.artyz.minigameapi.Instance.Lobby;
import com.artyz.minigameapi.Manager.SpectatorManager;
import com.artyz.paintball.PaintBall;
import org.bukkit.ChatColor;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class SpectatorCommand extends Command {

    private PaintBall main;
    private SpectatorManager spectatorManager;

    public SpectatorCommand(PaintBall main) {
        super(main, "spectator");

        this.main = main;
        this.spectatorManager = main.getSpectatorManager();

    }

    @Override
    public void execute(Player player, String[] args) {
        Lobby lobby = main.getLobbyManager().getLobbys(player);
        boolean spectate = spectatorManager.isSpectator(player);
        if (args.length == 0){
            if (!spectate){
                if (lobby == null){
                    player.sendMessage(ChatColor.RED + "You are not in lobby.");
                    return;
                }

                lobby.setReady(player,false);
                spectatorManager.setSpectator(player,true);
                player.sendMessage(ChatColor.GRAY + "You are now on spectator mode.");
            }else{
                lobby.setReady(player,false);
                spectatorManager.setSpectator(player,false);
                player.sendMessage(ChatColor.GRAY + "You are no longer in spectator mode.");
                player.sendMessage(ChatColor.GRAY + "You are now unready </ready> to ready");
            }
        } else if (args.length == 1 && args[0].equalsIgnoreCase("leave")) {

            if (lobby == null){
                player.sendMessage(ChatColor.RED + "You are not in lobby.");
                return;
            }

            if (spectatorManager.isSpectator(player) == true){
                spectatorManager.removeSpectator(player);
                spectatorManager.setSpectator(player,false);
                player.sendMessage(ChatColor.GRAY + "You are leaving spectator mode.");
            }
        }
    }
}

```