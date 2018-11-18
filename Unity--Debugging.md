# Logging
normal logging.
```
        Debug.Log("LOG!");
        Debug.LogFormat("LOG! (normal){0}", 1 + 1);
        Debug.Log($"LOG! (zero padding3){1 + 1:000}");

        // WARNING
        Debug.LogWarning("WAR!");
        string aaa = "a";
        Debug.LogWarningFormat($"WAR! (space padding5){0, 5}", aaa);
        Debug.LogWarning($"WAR! (space padding5){aaa:5}");

        // ERROR
        Debug.LogError("ERR!");
        Debug.LogError(string.Format("ERR! (bracket){{{0}}}", 0.25));
        Debug.LogError($"ERR! (bracket){{{0.25}}}");
```

object specific
(clicked the log message in console, specific object marked)
```
        // Object specific
        Debug.Log("message for this object", this);
        Debug.Log("message for other object", other);
```

