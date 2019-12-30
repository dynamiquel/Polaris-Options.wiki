# Introduction
TryGetValue is a method within the OptionsManager class that takes a Key as a parameter. If an object can be found with the specified key, then true is returned and the object is passed as an out parameter.

This method is very similar to the GetValue method, except you are notified if no object exists within the specified Key.

# How to use
There are 3 variations of the TryGetValue method.

## 1. bool TryGetValue(string key, out dynamic result) > I believe this doesn't even do anything.
This variation will try to find any type of object that is found with the given Key. If an object could be found, true is returned, else false.

```
bool success = TryGetValue("Master Volume", out dynamic result);

if (success)
{
    AudioSource.volume = result;
}
```

## 2. bool TryGetValue<T>(string key, out T result)
This variation will try to find an object that is found with the specified key and attempt to cast it to the given type. If an object could be found and can be casted to the given type, true is returned, else false.

```
bool success = TryGetValue("Master Volume", out float result);

if (success)
{
    AudioSource.volume = result;
}
```

## 3. bool TryGetValue<T>(string key, out T result, T defaultValue)
This variation works the same as the previous one, except if no object can be found, then it attempts to set the value at the specified Key with the given defaultValue.

```
bool success = TryGetValue("Master Volume", out float result, 0.75f);

// If "Master Volume" already had a value of 0.5f, result would be 0.5f, else, result would be 0.75f.
if (success)
{
    AudioSource.volume = result; 
}
```