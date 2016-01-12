First off, you will need to add the RPGuildsAPI as a jar reference and you will need to import the following package into your class file:

`imports me.XxXYaJrAbXxX.Characters.DataCollect`

To collect data, you will need to instantiate the GetData.class file and to do that, in your *Mainclass.class* file, you will need to declare at the top: 

`private me.XxXYaJrAbXxX.Characters.Utilities pluginRPGuildsAPI;`

`private RPGuildsAPI = pluginRPGuildsAPI.RPGuildsAPI`

`private GetData GetData = new GetData(RPGuildsAPI)`

This now allows you to call any function within the *GetData.class* file as this created an instance of the JavaPlugin in the RPGuildsAPI allowing you to get date from it's configs. There are 2 methods you can use in this file; `GetData.get(String PlayerName, String Path)` and `GetData.getDefaultConfig(String Path)`

This allows you to collect data from the player data files (get method) and also the config file (getDefaultConfig method).

This is the data collection method for the player data:

    public String get(String player, String path) {
		Config PlayerData = new Config(GetData.Utilities, player);
		String data = PlayerData.getString(path);
		return data;
	}

This is the data collection method for the default config:

    public static Object getDefaultConfig(String string) {
		try {
			Object data = Utilities.getConfig().options().configuration().get(string);
			return data;
		} catch (NullPointerException e) {
			logger.log(Level.SEVERE, ChatColor.RED + "Error Code: NPE-GD.30");
		}
		return null;
	}

To set data in a player data file, you will need to import the following package into your class file:

`imports me.XxXYaJrAbXxX.Characters.FileWriter`

You will also need to instantiate this at the top of your *Mainclass.class* by declaring `private SetData SetData = new SetData(this, GetData)`

You can only set data in a data file or regenerate a player data file with the following:

`SetData.set(String Playername, String Path, String Value)`

`SetData.generatePlayerData(String playername)`

You can parse data as string if need be.

The default format for the player data is as follows:

    selected: '1'
    character1:
      name: ''
      gender: ''
      race: ''
      class: ''
      alignment: ''
      hometown: ''
      magic:
        pyromancy: ''
        aquamancy: ''
        aeromancy: ''
        geomancy: ''
        restoration: ''
        illusion: ''
        psionics: ''
        druidry: ''
        bloodmagic: ''
        necromancy: ''
    character2:
      name: ''
      gender: ''
      race: ''
      class: ''
      alignment: ''
      hometown: ''
      magic:
        pyromancy: ''
        aquamancy: ''
        aeromancy: ''
        geomancy: ''
        restoration: ''
        illusion: ''
        psionics: ''
        druidry: ''
        bloodmagic: ''
        necromancy: ''
    pregenerated: 'true'

So for the path to necromancy would be `GetData.get(playername, "character" + selected + ".magic.necromancy");` providing you have gotten the selected value before you run that code.