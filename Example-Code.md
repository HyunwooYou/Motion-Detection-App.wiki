# How to extract tweets from twitter with scribe OAuth Library.

1. [Twitter developer](https://dev.twitter.com/products/web) 사이트 접속  
2. 새로운 App 생성  
3. 양식에 맞추어 정보 기재
4. 요구사항 작성 이후 Customer Key, Secret Key 획득 
5. 사용자로부터 Access Token 수집 
6. Access Token을 사용하여 Tweet 추출 

***
### 1. Member variables for authentication

- Twitter 개발자 페이지에서 얻은 값을 설정합니다. 

      private static final String YOUR_API_KEY = "Consumer Key"; 
      private static final String YOUR_API_SECRET = "Consumer Secret"; 

      private static final String HOST = "http://localhost:9000";
      private static final String CALLBACK_URL = "/twitter/callback"; 
      //API End point
      private static final String PROTECTED_RESOURCE_URL = "https://api.twitter.com/1.1/account/verify_credentials.json";

***
### 2. Execute authentication process to obtain access token.
- OAuthService : 인증 프로세스에서 사용됩니다.
- HttpServletRequest : 서버로의 요청시 사용됩니다. 
- HttpServletResponse : 사용자에 대한 응답시 사용됩니다. 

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
