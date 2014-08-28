#Tracking

##Sony Tracking

###What to track
Make sure to track all links that link out of the site.  Track all pages/sections as page tracking.  Track all video start and if possible percentage of complete 25%, 50%, 75%, and 100%.

####Page embed

This needs to be on every page.  The s_code_external.js library is used for sites that do not live on sonypictures.com.  If the site lives on sonypictures.com for HTTPS use https://secure.sonypictures.com/global/scripts/s_code.js or for HTTP use http://www.sonypictures.com/global/scripts/s_code.js.

<script type="text/javascript" src="https://secure.sonypictures.com/global/scripts/s_code_external.js"></script>
    <script type="text/javascript">
      s.pageName="us:movies:nogooddeedl:tumblr:index.html";
      s.channel=s.eVar3="us:movies";
      s.prop3=s.eVar23="us:movies:nogooddeed";
      s.prop4=s.eVar4="us:nogooddeed";
      s.prop5=s.eVar5="us:movies:blog";
      s.prop11="us";
     /************* DO NOT ALTER ANYTHING BELOW THIS LINE ! **************/
     var s_code_session = s.t();
     if (s_code_session) {
    document.write(s_code_session); }
    </script>

####Page tracking

This page tracking javascript should be used if a section/page is not being tracking by the the above page embed tracking.  The following is an example of an about section/page tracking.

`sCode.trackPageView('about');`

####Outbound link tracking

All links that send the user outside of the site needs to have outbound tracking.  The following is an example tracking for button/link that sends the user to a youtube experience.

`sCode.trackOutboundClick('youtube','youtube_button');`

####Video tracking

Track all video starts.  If possible track the percentage the user has gone through the video (25%,50%, 75%, 100%).

`sCode.trackVideo('trailer','start');`
`sCode.trackVideo('trailer','25%');`
`sCode.trackVideo('trailer','50%');`
`sCode.trackVideo('trailer','75%');`
`sCode.trackVideo('trailer','100%');`