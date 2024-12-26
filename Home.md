# YB.ParseLiveQueryDotNet Wiki

Welcome to the **YB.ParseLiveQueryDotNet** Wiki! This comprehensive guide will help you integrate Parse Live Queries into your .NET applications seamlessly, leveraging the power of **LINQ** and **Rx.NET** for robust real-time data handling. Whether you're building chat applications, e-commerce platforms, or AI-driven solutions, this library provides the tools you need to create responsive and dynamic applications.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Getting Started](#getting-started)
4. [LINQ with YB.ParseLiveQueryDotNet](https://github.com/YBTopaz8/Parse-LiveQueries-DOTNET/wiki/LINQ-with-YB.ParseLiveQueryDotNet)
  
5. [Rx.NET with YB.ParseLiveQueryDotNet](https://github.com/YBTopaz8/Parse-LiveQueries-DOTNET/wiki/Rx.NET-with-YB.ParseLiveQueryDotNet)
   
6. [Advanced Topics](https://github.com/YBTopaz8/Parse-LiveQueries-DOTNET/wiki/Advanced-Topics)
7. [Helper Methods/Converters](#helper-methods)
8. [Contributing](#contributing)
9. [License](#license)

---

## Introduction

**YB.ParseLiveQueryDotNet** is a robust .NET library that extends the capabilities of Parse Live Queries by integrating **LINQ** and **Rx.NET**. This integration empowers developers to perform complex queries and handle real-time data streams efficiently, enabling the creation of dynamic and responsive applications across various domains.

### Key Features

- **LINQ Support**: Leverage the power of LINQ to perform complex queries on live data streams.
- **Rx.NET Integration**: Utilize Reactive Extensions for handling asynchronous data streams and event-based programming.
- **Real-Time Updates**: Receive real-time updates from your Parse server with minimal latency.
- **Easy Subscription Management**: Simplify the process of subscribing to and managing live queries.
- **Extensive Documentation**: Comprehensive examples and explanations to facilitate ease of use.

---

## Installation

You can install **YB.ParseLiveQueryDotNet** via **NuGet** using the following commands:

### .NET CLI

```bash
dotnet add package YB.ParseLiveQueryDotNet --version 3.0.0
```

### Package Manager Console

```powershell
Install-Package YB.ParseLiveQueryDotNet -Version 3.0.0
```

Ensure that you have the latest version by checking the [NuGet Gallery](https://www.nuget.org/packages/YB.ParseLiveQueryDotNet/).

---

## Getting Started

Before diving into advanced features, let's set up a basic connection to Parse Live Queries and handle simple events.

### Basic Setup

```csharp
using YB.ParseLiveQueryDotNet;
using System;
using System.Diagnostics;

public class LiveQuerySetup
{
    public void SetupLiveQuery()
    {
        try
        {
            var query = ParseClient.Instance.GetQuery("TestChat");
            var subscription = LiveClient.Subscribe(query);

            LiveClient.ConnectIfNeeded();

            // Rx event streams
            LiveClient.OnConnected
                .Subscribe(_ => Debug.WriteLine("LiveQuery connected."));
            LiveClient.OnDisconnected
                .Subscribe(info => Debug.WriteLine(info.userInitiated
                    ? "User disconnected."
                    : "Server disconnected."));
            LiveClient.OnError
                .Subscribe(ex => Debug.WriteLine("LQ Error: " + ex.Message));
            LiveClient.OnSubscribed
                .Subscribe(e => Debug.WriteLine("Subscribed to: " + e.requestId));

            // Handle object events (Create/Update/Delete)
            LiveClient.OnObjectEvent
                .Where(e => e.subscription == subscription)
                .Subscribe(e =>
                {
                    // Handle different event types
                    switch (e.evt)
                    {
                        case Subscription.Event.Create:
                            // Handle creation
                            break;
                        case Subscription.Event.Update:
                            // Handle update
                            break;
                        case Subscription.Event.Delete:
                            // Handle deletion
                            break;
                        default:
                            break;
                    }
                });
        }
        catch (Exception ex)
        {
            Debug.WriteLine("SetupLiveQuery Error: " + ex.Message);
        }
    }
}
```

### Explanation

The above code sets up a basic live query subscription to the `TestChat` class. It connects to the Parse Live Query server, subscribes to events, and handles connection-related events using Rx.NET.

---

## Helper Methods

### From Custom Class to ParseObject and Vice Versa
```

public static class ObjectMapper
{
    /// <summary>
    /// Maps values from a dictionary to an instance of type T.
    /// Logs any keys that don't match properties in T.
    ///     
    /// Helper to Map from Parse Dictionnary Response to Model
    /// Example usage TestChat chat = ObjectMapper.MapFromDictionary<TestChat>(objData);    
    /// </summary>
    public static T MapFromDictionary<T>(IDictionary<string, object> source) where T : new()
    {
        // Create an instance of T
        T target = new T();

        // Get all writable properties of T
        var properties = typeof(T).GetProperties(BindingFlags.Public | BindingFlags.Instance)
            .Where(p => p.CanWrite)
            .ToDictionary(p => p.Name, p => p, StringComparer.OrdinalIgnoreCase);

        // Track unmatched keys
        List<string> unmatchedKeys = new();

        foreach (var kvp in source)
        {
            if (properties.TryGetValue(kvp.Key, out var property))
            {
                try
                {
                    // Convert and assign the value to the property
                    if (kvp.Value != null && property.PropertyType.IsAssignableFrom(kvp.Value.GetType()))
                    {
                        property.SetValue(target, kvp.Value);
                    }
                    else if (kvp.Value != null)
                    {
                        // Attempt conversion for non-directly assignable types
                        var convertedValue = Convert.ChangeType(kvp.Value, property.PropertyType);
                        property.SetValue(target, convertedValue);
                    }
                }
                catch (Exception ex)
                {
                    Debug.WriteLine($"Failed to set property {property.Name}: {ex.Message}");
                }
            }
            else
            {
                // Log unmatched keys
                unmatchedKeys.Add(kvp.Key);
            }
        }

        // Log keys that don't match
        if (unmatchedKeys.Count > 0)
        {
            Debug.WriteLine("Unmatched Keys:");
            foreach (var key in unmatchedKeys)
            {
                Debug.WriteLine($"- {key}");
            }
        }

        return target;
    }

    public static Dictionary<string, object> ClassToDictionary<T>(T obj) where T : class
    {
        if (obj == null)
        {
            return null;
        }

        var dictionary = new Dictionary<string, object>();
        var properties = typeof(T).GetProperties(BindingFlags.Public | BindingFlags.Instance);

        foreach (var property in properties)
        {
            string name = property.Name;
            object value = property.GetValue(obj);

            if (value != null)
            {
                dictionary[name] = ConvertValueForDictionary(value);
            }
        }

        return dictionary;
    }

    private static object ConvertValueForDictionary(object value)
    {
        if (value == null)
        {
            return null;
        }

        Type valueType = value.GetType();

        if (valueType.IsPrimitive || value is string)
        {
            return value;
        }

        if (value is DateTime dateTime)
        {
            return new Dictionary<string, object>
            {
                { "__type", "Date" },
                { "iso", dateTime.ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ss.fffZ") }
            };
        }

        if (value is byte[] byteArray)
        {
            return new Dictionary<string, object>
            {
                { "__type", "Bytes" },
                { "base64", Convert.ToBase64String(byteArray) }
            };
        }

        if (value is Stream stream)
        {
            using var memoryStream = new MemoryStream();
            stream.CopyTo(memoryStream);
            return new Dictionary<string, object>
            {
                { "__type", "Bytes" },
                { "base64", Convert.ToBase64String(memoryStream.ToArray()) }
            };
        }

        if (value is IList<object> list) // Handle generic IList
        {
            var convertedList = new List<object>();
            foreach (var item in list)
            {
                convertedList.Add(ConvertValueForDictionary(item));
            }
            return convertedList;
        }

        if (value is IDictionary<string, object> dictionary)
        {
            var convertedDictionary = new Dictionary<string, object>();
            foreach (var key in dictionary.Keys)
            {
                convertedDictionary[key] = ConvertValueForDictionary(dictionary[key]);
            }
            return convertedDictionary;
        }

        // Handle nested custom objects recursively
        if (value.GetType().IsClass && value.GetType() != typeof(string))
        {
            return ClassToDictionary(value); // Call without className
        }

        return value?.ToString(); // Handle null and other types
    }
}
```

## Contributing

Contributions are welcome! To contribute to **YB.ParseLiveQueryDotNet**, please follow these steps:

1. **Fork the Repository**: Click the "Fork" button on the GitHub repository page.
2. **Clone Your Fork**:
    ```bash
    git clone https://github.com/YBTopaz8/parse-live-query-dotnet.git
    ```
3. **Create a Branch**:
    ```bash
    git checkout -b feature/your-feature-name
    ```
4. **Make Your Changes**: Implement your feature or fix.
5. **Commit Your Changes**:
    ```bash
    git commit -m "Add feature: your-feature-name"
    ```
6. **Push to Your Fork**:
    ```bash
    git push origin feature/your-feature-name
    ```
7. **Create a Pull Request**: Navigate to the original repository and create a pull request.

Please ensure that your code follows the project's coding standards and includes appropriate tests and documentation.

---

## License

**YB.ParseLiveQueryDotNet** is released under the [MIT License](LICENSE).

---

Thank you for using **YB.ParseLiveQueryDotNet**! I hope this wiki helps you build powerful and responsive .NET applications with ease. If you have any questions or need further assistance, feel free to open an issue or reach out to the community.