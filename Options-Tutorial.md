This page will contain a detailed example of a program using the Options system.

_Just in case you didn't understand my documentation._

```
// Loads the default file (main volume).
// In this case, since it doesn't yet exist, it will create an empty file and load it.
Options.Load();

// Currently the YAML file looks like this:
// {}

// Note, the above file will be stored at 'Application.persistentDataPath/Options.yml'.

// If the "Username" option doesn't exist, creates it.
// In this case, "Username" doesn't exist, so "Username" = "Polaris"
if (!OptionsManager.ContainsKey("Username"))
{
    OptionsManager.SetValue("Username", "Polaris");
}

// Gets the value within the "Username" option.
string username = OptionsManager.GetValue("Username");

Debug.Log(username);
// Prints "Polaris"

// This code functions the same as the code above.
string usernameAlt = OptionsManager.GetValue("Username", "Polaris");
Debug.Log(usernameAlt);
// Prints "Polaris"


bool developerMode = OptionsManager.GetValue("Developer Mode", false);

float resX = OptionsManager.GetValue("Video:Resolution:X", 3840);
float resY = OptionsManager.GetValue("Video:Resolution:Y", 2160);
float refreshRate = OptionsManager.GetValue("Video:Resolution:Refresh Rate", 60);

bool success = OptionsManager.TryGetValue("Audio:Master Volume", out float result, 1f);

if (success)
{
    AudioListener.volume = result;
}

int playerLevel = OptionsManager.GetValue("Player Level", 0);

int playerSkillPoints = OptionsManager.GetValue<int>("Skill Points", 0);

OptionsManager.Save();

// Currently the YAML file looks like this:
// Username: Polaris
// Developer Mode: false
// Video:
//   Resolution:
//      X: 3840
//      Y: 2160
//      Refresh Rate: 60
// Audio:
//   Master Volume: 1
// Player Level: 0
// Skill Points: 0


OptionsManager.SetValue("Video:Resolution:X", 1920);
OptionsManager.SetValue("Video:Resolution:Y", 1080);

// Note we didn't save the above changes.
OptionsManager.Load();

// Currently the YAML file looks like this:
// Username: Polaris
// Developer Mode: false
// Video:
//   Resolution:
//      X: 3840
//      Y: 2160
//      Refresh Rate: 60
// Audio:
//   Master Volume: 1
// Player Level: 0
// Skill Points: 0


OptionsManager.SetValue("Video:Resolution:X", 1920);
OptionsManager.SetValue("Video:Resolution:Y", 1080);

OptionsManager.Save();


// Currently the YAML file looks like this:
// Username: Polaris
// Developer Mode: false
// Video:
//   Resolution:
//      X: 1920
//      Y: 1080
//      Refresh Rate: 60
// Audio:
//   Master Volume: 1
// Player Level: 0
// Skill Points: 0


// Returns the value in the option "Username", if no value exists, set it to "Jeff".
string username2 = OptionsManager.GetValue("Username", "Jeff");
Debug.Log(username2);
// Prints "Polaris" since the "Username" key already has a value ("Polaris").


OptionsManager.Load("{Application.persistentDataPath}/Network Settings.yml");

float ping = OptionsManager.GetValue("NetworkSettings/Max Ping", 90);
OptionsManager.SetValue("NetworkSettings/Max Ping", 75);
string serverRegion = OptionsManager.GetValue("NetworkSettings/Server Region", "EU");

Debug.Log(ping);
Debug.Log(serverRegion);
// Prints:
// 90
// EU

OptionsManager.SetValue("Audio:Master Volume", 0.6f);

OptionsManager.Save();

// Currently the main YAML file looks like this:
// Username: Polaris
// Developer Mode: false
// Video:
//   Resolution:
//      X: 1920
//      Y: 1080
//      Refresh Rate: 60
// Audio:
//   Master Volume: 0.6
// Player Level: 0
// Skill Points: 0


// Currently the Network Settings YAML file looks like this:
// Max Ping: 75
// Server Region: EU

