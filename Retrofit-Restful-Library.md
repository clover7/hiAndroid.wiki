# Retrofit 2.0 
Square라는 회사에서 만든 REST API통신을 위한 Android/JAVA 라이브러리
- Annotations 기반으로 주소와 연결 방식을 정의. 

URL parameter replacement and query parameter support
Object conversion to request body (e.g., JSON, protocol buffers)
Multipart request body and file upload
Note: This site is still in the process of being expanded for the new 2.0 APIs.

***

0. 해당 Library Gradle 추가 

`dependencies {
    compile 'com.squareup.retrofit2:retrofit:2.0.1'
    compile 'com.squareup.retrofit2:converter-jackson:2.0.1'
}`


1. 호출할 HTTP API를 interface class에 선언

`public interface GitHub {
    @GET("/repos/{owner}/{repo}/contributors")
    Call<List<Contributor>> contributors(
            @Path("owner") String owner,
            @Path("repo") String repo); 
}`

2. Retrofit로 선언한 클래스를 구현한다. 

` Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(API_URL)
                .addConverterFactory(JacksonConverterFactory.create())
                .build(); 
   // Create an instance of our GitHub API interface.
   GitHub github = retrofit.create(GitHub.class);`

3. 해당 서비스 호출하고, 응답값을 받아 처리한다. 

' Call<HashMap<String,Object>> callyoungInit = github.youngInit(SVC_AUTH_KEY, MBRID);
        callyoungInit.enqueue(new Callback<HashMap<String,Object>>() {
            @Override
            public void onResponse(Call<HashMap<String,Object>> call, Response<HashMap<String,Object>> response) {

                if (!response.isSuccessful()) {
                    result += "error response, no access to resource?";
                    System.out.println(call.request().url() + ": failed: " + response.code());
                    return;
                } else {
                    // tasks available
                    result += "tasks available : " + response.message() + " \n"
                            + "raw : " + response.raw() + " \n"
                            + "body : " + response.body();
                    parseJSONData(response.body());
                }
                Log.d(TAG, ">> onResponse : " + result);
                mProgress.dismiss();
            }

            @Override
            public void onFailure(Call<HashMap<String, Object>> call, Throwable t) {
                result += t.getMessage();
                Log.d(TAG, ">> onFailure : " + result);
            }
        });'

***
참고

Retrofit : http://square.github.io/retrofit/

Retrofit 2과 함께하는 정말 쉬운 HTTP : https://realm.io/kr/news/droidcon-jake-wharton-simple-http-retrofit-2/

Use annotations to describe the HTTP request:

http://instructure.github.io/blog/2013/12/09/volley-vs-retrofit/