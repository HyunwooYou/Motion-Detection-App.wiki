# The mathematical formulas used in the application

***
### 1. Inclination

- Null
      
      /**
      * 기울기를 반환한다.
      * @param prevX : 현재 X 값에서 -10을 한 값.
      * @param prevY : 이전 에너지 값.
      * @param currX : 이전 X 값에서 +10을 한 값.
      * @param currY : 현재 에너지 값.
      * @return 기울기.
      */
      private int getInclination(int prevX, int prevY, int currX, int currY) {
         int inclination;

         if((currX - prevX) != 0){ // ArithmeticException : divide by zero.
             inclination = (int)(((float)(currY - prevY)/(float)(currX - prevX))*10);
         }else{
             inclination = 0;
         }

         return inclination;
      }

***
### 2. Standard Deviation
- Null

      @RequestMapping(value ="/signin", method = RequestMethod.GET) 
      public void signin(HttpServletRequest request, HttpServletResponse response)throws IOException {

        OAuthService service = new ServiceBuilder()
          .provider(TwitterApi.Authenticate.class)
          .apiKey(YOUR_API_KEY)
          .apiSecret(YOUR_API_SECRET)
          .callback(HOST + CALLBACK_URL)
          .build();

        Token requestToken = service.getRequestToken();
        String redirectURL = service.getAuthorizationUrl(requestToken);

        response.sendRedirect(redirectURL);
      }

***
### 3. The process of retrieving tweets using access token.
- Model : Server에서 Client로 Tweet 정보를 전달하는 객체입니다.
- JSONObject : 특정 데이터를 JSON 형식으로 변경하는 객체입니다.  
    
      @RequestMapping(value ="/callback", method = RequestMethod.GET)
      public String callback(@RequestParam(value = "oauth_token", required = false) String oauth_token,
      @RequestParam(value = "oauth_verifier", required = false) String oauth_verifier,
        HttpServletRequest request, HttpServletResponse response, Model model) {            

        OAuthService service = new ServiceBuilder()
          .provider(TwitterApi.Authenticate.class)
          .apiKey(YOUR_API_KEY)
          .apiSecret(YOUR_API_SECRET)
          .callback(HOST + CALLBACK_URL)
          .build();

        final Verifier verifier = new Verifier(oauth_verifier);
        final Token requestToken = new Token(oauth_token, oauth_verifier);
        final Token accessToken = service.getAccessToken(requestToken, verifier);

        final OAuthRequest oauthRequest = new OAuthRequest(Verb.GET, PROTECTED_RESOURCE_URL, service);
        service.signRequest(accessToken, oauthRequest);

        final Response resourceResponse = oauthRequest.send();     
        final JSONObject obj = new JSONObject(resourceResponse.getBody());
    
        String twitterId = obj.getString("id_str");
        String name = obj.getString("name");
        String profileImageUrl = obj.getString("profile_image_url");

        model.addAttribute("id", twitterId);
        model.addAttribute("name", name);
        model.addAttribute("imageUrl", profileImageUrl);
  
        request.getSession().setAttribute("TWITTER_ACCESS_TOKEN", accessToken);

        return "twitter/profile";
      }
