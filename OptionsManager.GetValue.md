# Introduction
GetValue is a method within the Options.OptionsManager class that takes a Key as a parameter and if the key exists, it returns the value of that key, else, returns a default value.

This method or the TryGetValue method will often be the most used method you will use within Polaris.Options as it is required to the get the user's options.

# How to use
There are 4 variations of GetValue, each offering a different purpose. 

Variations 3 and 4 are recommended over 1 and 2 as it may reduce the number of runtime errors.

## 1. dynamic GetValue(string key)
This method takes a Key as a parameter and returns which ever object is found in that key. If no value is found with the specified key, then an integer of 0 is returned.

`float value = OptionsManager.GetValue("Master Volume");`

## 2. dynamic GetValue(string key, dynamic defaultValue)
This method does the exact same as the previous method, except, if no value is found, then it will try to set the defaultValue.

`float value = OptionsManager.GetValue("Master Volume", 0.75f);`

## 3. T GetValue<T>(string key)
This method takes a Key as a parameter as well as a type. If the object found in the Key is the same type (or can be casted to that type), then the object will be returned. Else, a default object based on the given type will be returned.

Assuming the "Master Volume" value is equal to 0.5f.

`float value = OptionsManager.GetValue<float>("Master Volume"); // Valid`

`double doubleValue = OptionsManager.GetValue<double>("Master Volume"); // Valid`

`bool boolValid = OptionsManager.GetValue<bool>("Master Volume"); // Invalid`

## 4. T GetValue<T>(string key, T defaultValue)
This method does the exact same as the previous, except, if no value is found, then it will try to set the defaultValue.

Assuming the "Master Volume" value is equal to 0.5f.

```
float value = OptionsManager.GetValue<float>("Master Volume", 0.75f); // If value is present, will return 0.5f, else, 0.75f.

double doubleValue = OptionsManager.GetValue<double>("Master Volume", 0.75); // If value is present, will return 0.5d, else, 0.75d.

bool boolValid = OptionsManager.GetValue<bool>("Master Volume", true); // If value is present, will return false, else, true.
```

Below shows how this method can be useful:

```
// Traditional way
if (!OptionsManager.ContainsKey("Username"))
{
    OptionsManager.SetValue("Username", "Polaris");
}

string username = OptionsManager.GetValue("Username");

Debug.Log(username)


// Using this method
string username = OptionsManager.GetValue("Username", "Polaris");

Debug.Log(username);
```