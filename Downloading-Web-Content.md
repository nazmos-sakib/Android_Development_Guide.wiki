### WebClient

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