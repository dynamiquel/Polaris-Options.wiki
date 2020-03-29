_This is my first attempt creating documentation, so it's probably pretty poor._

_Many parts of this documentation was written before I merged Polaris Options with Polaris IO (when Polaris Options serialised and deserialsed YAML soley with YamlDotNet). So you'll probably notice a lot of YAML references :)_ 

_All future development will focus on YAML within Polaris IO. However, I'll keep it extensible enough to work with any YAML-like serialiser/deserialiser (such as JSON and XML)._

# Introduction
Options is a subset of Polaris that allows developers to easily **create**, **set** and **manage** user options within their game.

It is designed to be a complete replacement for **[Unity PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html)** that offers more features whiles being almost as easy to use.

If you are coming from **[Unity PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html)**, the syntax is very similar and you should feel at home. However, if you want to come out of your box, you can use Options to do **much more** (it just requires a bit of learning).

Remember, this is designed for user options, therefore it's supposed to be super easy for the user to edit. **Data is not serialised.**

## Brief summary
1. Option files are read and converted to dictionaries within the OptionsManager.
2. The options in the OptionsManager can be read, set and deleted.
3. The options in the OptionsManager can then be saved back to their original files.


## OptionsManager
The OptionsManager is the class that you will be using to use Polaris.Options and contains the following public methods.

1. [GetValue](https://github.com/dynamiquel/Polaris/wiki/Options.OptionsManager.GetValue)
2. [TryGetValue](https://github.com/dynamiquel/Polaris/wiki/Options.OptionsManager.TryGetValue)
3. SetValue
4. Delete
5. DeleteAll
6. Save
7. Load
8. ContainsKey

# FAQ
## How are the options saved?
Options are **split** into Volumes (a Volume is essentially a file). By default, a main Volume is used and is located at '[Application.persistentDataPath](https://docs.unity3d.com/2019.3/Documentation/ScriptReference/Application-persistentDataPath.html)/Options.yml'.

When the OptionsManager.Save() method is called, every option is saved in their allocated Volume. If you are only using the default Volume, then all your options will be saved at: '[Application.persistentDataPath](https://docs.unity3d.com/2019.3/Documentation/ScriptReference/Application-persistentDataPath.html)/Options.yml'.

The file will be formatted as a **YAML file** as they are really easy to understand and edit, making it ideal for saving user options.

The format may look something like this:
```
Video:
  Resolution:
    X: 3840
    Y: 2160
    R: 60
Audio:
  Master Volume: 0.75
```

## How are the options structured?
Options are structured in a way that allows them to be stored across **different files** and allows them to be **infinitely nested**.

What this means is that you can have a file called 'VideoAudioOptions.yml' soley for Video and Audio options, as well as a file called 'Keybinds.yml' that is for user keybinds.

Every file is converted to a Volume. The program will name the Volume as the **filename without the extension**, and store its **file path** so it can be saved later.

For example, if we had a file located at 'Documents/GameName/VideoAudioOptions.yml', a Volume named 'VideoAudioOptions' will be created and will store the path 'Documents/GameName/VideoAudioOptions.yml'.

By default, a **main Volume** named 'Options' will be located at '[Application.persistentDataPath](https://docs.unity3d.com/2019.3/Documentation/ScriptReference/Application-persistentDataPath.html)/Options.yml'. If you intend only to use this main Volume, you don't need to worry about how Volumes work or how the program saves your options among different files.

Volumes can contain the following **known** supported data types:
1. Booleans
2. Integers
3. Floats
4. Doubles
5. Strings
6. Dictionaries.

So the YAML file could look something like this:
```
Username: Polaris
Developer Mode: false
Video:
  Resolution X: 3840
  Resolution Y: 2160
  Refresh Rate: 60
  Quality: 2
Audio:
  Master Volume: 0.75
```

But even better, the **dictionaries also support dictionaries**, so you can have **infinite groupings**.
```
Username: Polaris
Developer Mode: false
Video:
  Resolution:
    X: 3840
    Y: 2160
    R: 60
  Quality: 2
Audio:
  Master Volume: 0.75
```

## How do I reference an option?
You reference options using the 'Key' structure.

At the most basic level, if you wanted to reference the 'Master Volume' option, you would use the following Key
`"Master Volume"`. Just like how you would with **Unity's PlayerPrefs**.

However, if you wish to reference an option that is inside a dictionary/group, you will need to reference the dictionary key as well as the option key, using the `:` symbol as a seperator.

For example: `"Resolution:X"`.

For dictionaries in dictionaries, you would apply the same concept.

For example: `"Video:Resolution:X"`

Now, if you were to use multiple Volumes (files), you would also need to reference the Volume name. This is very similar to how you would reference a dictionary/group, except instead of using a `:` as the seperator, you would use a `/`.

For example: `"VideoAudioOptions/Resolution:X"`

The main Volume **doesn't** need to be referenced with a Volume name because if **no** Volume name is given, the program will **assume** you are referring to the main Volume.

## What is the 'main volume'?
The main Volume is one of the Volumes that does not to be referenced to. It is designed to make it **quicker** to reference different options as you do not need to reference the Volume name every time.

Let's say you primarly use one Volume called 'GeneralOptions', which has a few dozen options, including one named 'Playtime'. If you were to set this volume as the main Volume, instead of typing `"GeneralOptions/Playtime"`, you can just type `"Playtime"`.

By default, the main Volume is named 'Options' and is located at '[Application.persistentDataPath](https://docs.unity3d.com/2019.3/Documentation/ScriptReference/Application-persistentDataPath.html)/Options.yml'.

You can change which file is to be main Volume by changing the value of 'DefaultFileLocation'.

You can also disable the main Volume entirely by setting 'enableDefaultFile' to false.

## What can Options do that Unity PlayerPrefs can't?
Many things.
1. Choose where your options are saved.
2. Save and load options across multiple files.
3. Store more data types _(known to work: doubles, booleans, longs and dictionaries)_.
4. Groups and groups within groups _(technically dictionaries)_.
5. Easier to edit _(as it is YAML)_.
6. Limitless number of options _(well actually, it should be about 4 billion options per group)_.

Just in case you didn't know, you can store Vectors as a dictionary, useful huh?

So instead of doing this:

```
float x = PlayerPrefs.GetFloat("Vector3ExampleX");
float y = PlayerPrefs.GetFloat("Vector3ExampleY");
float z = PlayerPrefs.GetFloat("Vector3ExampleZ");
Vector3 v3 = new Vector3(x, y, z);
```

You can just get the dictionary directly and then convert it to a Unity.Vector3:

```
var v3Dict = OptionsManager.GetValue("Vector3Example")
Vector3 v3 = new Vector3(v3Dict["X"], v3Dict["Y"], v3Dict["Z"]);
```

Or even make your own Dictionary to Vector3 function.

## How do I create or update the value of an option?
See SetValue.

## How do I get the value of an option?
See [GetValue](https://github.com/dynamiquel/Polaris/wiki/Options.OptionsManager.GetValue) or [TryGetValue](https://github.com/dynamiquel/Polaris/wiki/Options.OptionsManager.TryGetValue).

## How do I delete an option?
See Delete.

## How do I save the options?
See Save.

## How do I load the options?
See Load.

## What can I name my options?
Your options (and the name of the dictionaries/groups) can be named **almost** whatever you want, so it doesn't matter what your naming convention is. Just remember, they are **strings**.

Their names cannot include:
* Colons (:) - as this is used to transverse dictionaries/groups.
* Forward slash (/) - as this is used to define a Volume.

Valid names:

```
"MasterVolume"
"masterVolume"
"Master_Volume"
"Master Volume"
"Master _ Volume "
```

Invalid names:

```
"Master/Main Volume" - the program will think you are looking for an option named "Main Volume" in the "Master" Volume.
"Master:Volume" - the program will think you are looking for an option named "Volume" in the "Master" dictionary/group.
```

## What data types can I use?
The **known** supported data types are:
1. [Booleans](https://docs.microsoft.com/en-gb/dotnet/csharp/language-reference/builtin-types/bool)
2. [Integers](https://docs.microsoft.com/en-gb/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)
3. [Floats](https://docs.microsoft.com/en-gb/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types)
4. [Doubles](https://docs.microsoft.com/en-gb/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types)
5. [Strings](https://docs.microsoft.com/en-gb/dotnet/csharp/language-reference/builtin-types/reference-types#the-string-type)
6. [Longs](https://docs.microsoft.com/en-gb/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)
7. [Dictionaries](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=netcore-3.1)

But the program actually treats every option as a **[dynamic](https://docs.microsoft.com/en-gb/dotnet/csharp/language-reference/builtin-types/reference-types#the-dynamic-type)**, so there's a good chance that most other data types/objects also work (assuming it can be converted to YAML data types).

## Are there any developer tools?
No. I was going to make some type of developer tool for the Options system, but I soon realised that it would have taken a long time to do, and wouldn't have been much more simplier than just editting the YAML file directly.

## Does the Options system work on all platforms?
It should do. It all depends on where you are choosing to save the Volume files. Unity's [Application.persistentDataPath](https://docs.unity3d.com/2019.3/Documentation/ScriptReference/Application-persistentDataPath.html) is the probably the best place to store your files as this directory is known to work on all platforms.

## Does the Options system require third-party tools?
Yes, [YamlDotNet](https://github.com/aaubry/YamlDotNet) is required to use this system.

## What happens if my Unity version is different?
It is possible that they will be issues when using Options with an older or newer version of Unity. To help combat this, this system is as close to .NET (Core) as possible; relying very little on Unity itself.

If there are any issues, it should be trivial to fix as the only parts of the program that uses Unity are:
1. The location of the default file/main Volume.
2. Debug outputs.

By just changing the two things above, you could even make Options work with CryEngine.

## How robust is it?
I am yet to rigorously test the Options system so I cannot say for sure; it has passed all testing so far.

## I think I can make improvements to the system.
Feel free to contribute your changes.

## Can I use this in my game?
Of course you can, the Options system uses the MIT licence.

## What about encryption?
Like **[Unity PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html)**, Options was designed to store user options/preferences (i.e: graphics settings, keybinds, mouse sensitivity). Since this type of data is supposed to be **easily edited** by the user, encryption was not considered during the design of this system.

Currently, there is still **no** encryption support.

We recommend you to use **[BinaryFormatter](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.formatters.binary.binaryformatter?redirectedfrom=MSDN&view=netcore-3.1)** to save data that you don't wish the user to edit, such as save game progress.

## What type of data should be saved in Options?
Options is designed to save **user options**, but can be technically be used to store other types of data (it's just that there's probably better ways to save other other types of data).

Generally speaking, if you can change it through the 'Options' or 'Settings' menu in a video game, then it should be saved with Options.

Below is a list of things that Options was designed for:
* Video options
* Audio options
* Chat options
* Network/multiplayer options
* Keybinds
* HUD options
* Input/control options
* Accessibility options
* Language
* First or last time logged in
* Most recently played game version

## Why YAML?
Short answer: I believe it's the best file format for something like this.

Long answer:

Options was originally inspired from Unreal's INI format; whiles working on Options, I soon realised that Unreal's INI format was limited and couldn't fufil the aims of Options.

I then decided to move onto JSON since I knew JSON could do what the Options system was supposed to do. However, the JSON file was fairly messy and required too much additional code.

I then decided to give YAML a go (first time using it), the text structure is cleaner, easier to understand and uses less lines than JSON whiles also providing similar functionality. It was an obvious choice.

## Do my Volume files need to have the .yml file extension?
No. The file extension can be **whatever you want** (it can even be nothing). The `.yml` extension was chosen because it automatically tells the OS which app to open and the visual formatting to apply, making it **easier** for users to edit.

For example, if you have [Visual Studio Code](https://code.visualstudio.com/) installed, when you double click the file ending in `.yml`, it will open the file in Visual Studio Code and automatically apply the YAML language mode.