Embedding works by using Lightning Out. 
The nksEmbeddedPlayerHelper script gets the relevant data through Apex and then builds the video HTML-tag with the data. The nksEmbeddedPlayer.cmp file displays the HTML-data.
When a new URL is planning to embed a video, remember to add the site's URL in the CORS list in Setup, otherwise visitors will get a 401 Unauthorized error.


## When creating a scratch org
- Add Innholdsbibliotek Guest User as a viewer to the Innholdsbiblioteket Library.
- Add the NKS_VideoPlayerCtrl.cls class in the permitted Apex Classes on the Innholdsbiblioteket User Profile: Sites -> Innholdsbiblioteket -> Public Access Settings -> Enabled Apex Class Access.
- Upload a video file
- Copy the embedding code on the video file and paste it into your website of choice.
- Add the website's URL in the CORS list in Setup.

PS: Remember to publish the community.
P.P.S: Subtitles do not work internally in Salesforce (only in Experience + Externally). This is due to CSP "media-src 'self'.

### Easy way to test Lightning Out - Create a Github site where you can embed your Lightning Out code:
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
