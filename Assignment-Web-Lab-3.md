# 1. Create an application which will display the desired videos based on the keywords entered by the user in the search tab (Hint: Youtube API)

I have made a simple UI page in and used Bootstrap for managing the layout of the webpage. I have used the form for submission of the query for video and also made a div class for putting the results back on the webpage.

```
<div class="row">
            <div class="col-md-8 col-md-offset-2">
                <form action="#">
                    <p><input type="text" id="search" placeholder="Enter here ...." autocomplete="off" class="form-control" /></p>
                    <p><input type="submit" value="Search" class="form-control btn btn-primary w100"></p>
                </form>
                <div id="results"></div>
            </div>
```
Image 1

I have changed the colors in the Style.css file
```
body { background: #7FFFD4; }
header { margin-top: 50px; }
header a { color: #9400D3; text-decoration: none; }
header a:hover { text-decoration: none; }
form { margin-top: 20px; }
form, #results { padding: 0 20px; }
.item { margin-bottom: 25px; }
.w100 { width: 100%; }

.btn-primary { background: #228B22; border-color: #ADFF2F; }
.btn-primary:hover, .btn-primary:active, .btn-primary:focus { background: black;  border-color: #F0E68C; }
```
First I created a project in Google Console and then add YouTube API and get the key from that. A function I made initialize() which is used to connect to the YouTubeAPI. 
```
function initialize() {
    gapi.client.setApiKey("#API KEY FROM GOOGLE");
    gapi.client.load("youtube", "v3", function () {
        // yt api is ready
    });
}
```



