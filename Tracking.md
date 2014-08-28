#Tracking

##Sony Tracking

###What to track
Make sure to track all links that link out of the site.  Track all pages/sections as page tracking.  Track all video start and if possible percentage of complete 25%, 50%, 75%, and 100%.

###Tracking Javascript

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
sCode.trackPageView('about');

####Outbound link tracking
sCode.trackOutboundClick('youtube','youtube');

####Video tracking
sCode.trackVideo('trailer','start');