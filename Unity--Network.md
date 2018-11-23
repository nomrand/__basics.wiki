# Rest I/F
## GET
### Text
In main-flow,
```
   StartCoroutine(GetText());
```

And in sub-routine
```
    IEnumerator GetText()
    {
        UnityWebRequest www = UnityWebRequest.Get(***URL***);
        // Send & Wait
        yield return www.SendWebRequest();

        if (www.isNetworkError || www.isHttpError)
        {
            // Error Route
            Debug.LogError(www.error);
        }
        else
        {
            // OK Route
            (***Some TextMesh***).text = www.downloadHandler.text;

            //  Or Bytes
            //           byte[] results = www.downloadHandler.data;
        }
    }
```

### Image (=Texture)
In sub-routine,

```
    IEnumerator GetImage()
    {
        UnityWebRequest www = UnityWebRequestTexture.GetTexture(***URL***);
        // Send & Wait
        yield return www.SendWebRequest();

        if (www.isNetworkError || www.isHttpError)
        {
            // Error Route
        }
        else
        {
            // OK Route
            (***Some Material***).mainTexture = ((DownloadHandlerTexture)www.downloadHandler).texture;
        }
    }
```

## POST
### Text
In sub-routine,

```
    IEnumerator PostData(string str)
    {
        List<IMultipartFormSection> formData = new List<IMultipartFormSection>();
        // set parameters ...
        formData.Add(new MultipartFormDataSection("text=" + str));

        UnityWebRequest www = UnityWebRequest.Post(***URL***, formData);
        // Send & Wait
        yield return www.SendWebRequest();

        if (www.isNetworkError || www.isHttpError)
        {
            // Error Route
        }
        else
        {
            // OK Route
            Debug.Log("Form upload complete!");
        }
    }
```

## Put
### Raw Bytes
In sub-routine,

```
    IEnumerator PutData(byte[] bytes)
    {
        UnityWebRequest www = UnityWebRequest.Put(***URL***, bytes);
        yield return www.SendWebRequest();

        if (www.isNetworkError || www.isHttpError)
        {
            Debug.Log(www.error);
        }
        else
        {
            Debug.Log("Upload complete!");
        }
    }
```

# WebSocket
## Client (=Unity)
