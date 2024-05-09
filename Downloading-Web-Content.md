### [Volley](https://google.github.io/volley/request.html)

> Volley is an HTTP library that makes networking for Android apps easier and most importantly, faster.<br>
> It runs on UI thread

Volley dependencies for **_Gradle_**
```
dependencies {
    implementation "com.android.volley:volley:1.2.1"
    //volley
    //implementation(libs.volley)
}
```
> 
```
        RequestQueue queue = new VolleyNetworkRequest(context);
        // Request a string response from the provided URL.
        StringRequest stringRequest = new StringRequest(Request.Method.GET, url,
                new Response.Listener<String>() {
                    @Override
                    public void onResponse(String response) {
                        // download successful.
                        
                    }
                }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {
                //error occure
            }
        });
        // Add the request to the RequestQueue.
        queue.add(stringRequest);
```

***

### [JSoup](https://jsoup.org/download)

Dependencies
```
implementation("org.jsoup:jsoup:1.17.2")
```


***
### [Apache File download](https://commons.apache.org/proper/commons-io/javadocs/api-2.4/org/apache/commons/io/FileUtils.html#copyURLToFile(java.net.URL,%20java.io.File,%20int,%20int))
> download something in byte <br>

```
implementation("commons-io:commons-io:2.16.1")
```
> 
```
import org.apache.commons.io.FileUtils;

File outputDir = context.getCacheDir();  
File f = File.createTempFile(word, ".mp3", outputDir); //create a file to save data

FileUtils.copyURLToFile(new URL(url),f);  //download data
```

***



### WebClient

with latest kotlin gradel file it is hard to use existence dependencies [ _**`compile 'net.sourceforge.htmlunit:htmlunit:2.22'`**_ ].<br>
Better download the dependency jar file and link it to the android studio.

Download Jar file [here](https://jar-download.com/artifacts/net.sourceforge.htmlunit/htmlunit/2.8/source-code/com/gargoylesoftware/htmlunit/WebClient.java)

How to add jar in Android studio watch [this](https://www.youtube.com/watch?v=4IG-1CgrkuY)

### OR 
in `_build.gradle.kts_` add 
```
implementation(fileTree(mapOf(
        "dir" to "/Users/....directory.../jar_files/",
        "include" to listOf("*.aar", "*.jar"),
    )))
```

## Implementation

```
        WebClient webClient = new WebClient(BrowserVersion.CHROME);
        webClient.getOptions().setJavaScriptEnabled(false);
        webClient.getOptions().setCssEnabled(false);
        //webClient.setAjaxController(new NicelyResynchronizingAjaxController());
        //webClient.waitForBackgroundJavaScript(3000);
        //webClient.waitForBackgroundJavaScriptStartingBefore(3000);
        HtmlPage page = webClient.getPage(url);

// Check the HTTP status code of the response
            int statusCode = page.getWebResponse().getStatusCode();

            if (statusCode == 404) {
                // Handle the 404 error here
                System.out.println("The page returned a 404 error (Page Not Found).");

            } else if (statusCode == 200) {
                // The page was successfully retrieved, continue processing
                // Find the <div> with id "pronun"
                HtmlDivision div = (HtmlDivision) page.getElementById("pronouncedContents");

                if (div != null) {
                    // Find the <a> element within the <div>
                    HtmlAudio audio = div.getFirstByXPath(".//audio");

                    if (audio != null) {
                        // Extract the src attribute from the <audio> element
                        src = audio.getAttribute("src");
                        System.out.println("Audio src: " + src);

                        // use case of the _**src**_
                        callback.onCallback(src);
                    } else {
                        System.out.println("No <audio> element found within the <div id=\"pronun\">.");
                        callback.onCallback(null);
                    }

                } else {
                    System.out.println("No <div id=\"pronun\"> found.");
                    callback.onCallback(null);
                }

            } else {
                // Handle other HTTP status codes if needed
                System.out.println("The page returned an unexpected status code: " + statusCode);
                callback.onCallback(null);
            }

```
### HttpURLConnection [-digitalocean Tutorial-](https://www.digitalocean.com/community/tutorials/java-httpurlconnection-example-java-http-request-get-post)

```
.
.
URL url = new URL("url string");
HttpURLConnection con = (HttpURLConnection) url.openConnection();
InputStream inStream = con.getInputStream();
InputStreamReader reader = new InputStreamReader(inStream);
BufferedReader in = new BufferedReader(reader));
String inputLine;
StringBuffer response = new StringBuffer();

while ((inputLine = in.readLine()) != null) {
	response.append(inputLine);
}
in.close();

// print result
System.out.println(response.toString());
.
.
.

```

***
### Image Download
```
public class ImageDownloader extends AsyncTask<String, Void, Bitmap> {
.
.
    protected String doInBackground(String... urls) {
    .
    .
    URL url = new URL(urls[0]);
    HttpURLConnection con = (HttpURLConnection) url.openConnection();
    con.connect();
    Bitmap bitmap = BitmapFactory.decodeStream( con.getInputStream());
    return bitmap;
    }

}

.
.
(){
  imageView.setImageBitmap(
    new ImageDownloader().execute("url).get()
  );
}

```