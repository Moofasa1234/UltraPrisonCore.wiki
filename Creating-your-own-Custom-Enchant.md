Create your own Custom Enchant
From version 1.1.12 of UltraPrisonCore you are able to create custom enchants. With little of Java Development knowledge along with Spigot API, you should be able to easily create your own enchants. Please see example how to create your custom enchants here

{

import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

/**
 * Main class of our plugin. Before creating a plugin, please make sure you have UltraPrisonCore and spigot in your classpath!
 */
public final class UltraPrisonTestEnchant extends JavaPlugin {

    private TestEnchant enchant;

    @Override
    public void onEnable() {

        //Firstly check if we have UltraPrisonCore loaded. Make sure to add depend: [UltraPrisonCore] into plugin.yml!

        if (Bukkit.getPluginManager().getPlugin("UltraPrisonCore") == null) {
            this.getLogger().warning("Unable to hook into UltraPrisonCore! Disabling...");
            this.getServer().getPluginManager().disablePlugin(this);
            return;
        }


        //Create our custom enchant
        this.enchant = new TestEnchant();

        //Register it
        this.enchant.register();

        //You are done. Have fun with your custom enchants! :)

    }

    @Override
    public void onDisable() {
        //You do not have to unregister the enchant. UltraPrisonCore will handle that for you :)
    }
}
}

import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

/**
 * Main class of our plugin. Before creating a plugin, please make sure you have UltraPrisonCore and spigot in your classpath!
 */
public final class UltraPrisonTestEnchant extends JavaPlugin {

    private TestEnchant enchant;

    @Override
    public void onEnable() {

        //Firstly check if we have UltraPrisonCore loaded. Make sure to add depend: [UltraPrisonCore] into plugin.yml!

        if (Bukkit.getPluginManager().getPlugin("UltraPrisonCore") == null) {
            this.getLogger().warning("Unable to hook into UltraPrisonCore! Disabling...");
            this.getServer().getPluginManager().disablePlugin(this);
            return;
        }


        //Create our custom enchant
        this.enchant = new TestEnchant();

        //Register it
        this.enchant.register();

        //You are done. Have fun with your custom enchants! :)

    }

    @Override
    public void onDisable() {
        //You do not have to unregister the enchant. UltraPrisonCore will handle that for you :)
    }
}





    }