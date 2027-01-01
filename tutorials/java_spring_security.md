# JAVA SPRING SECURITY

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

## 📌 Java EE User's Session Paylaşımı

Tek bir sunucu (farklı cluster'lar olmadan) üzerinde uygulamaların (farklı war uygulamalarının) session paylaşımı için sunulanlar: <https://docs.oracle.com/cd/E28280_01/web.1111/e13712/sessions.htm#WBAPP309>

- Memory (single-server, non-replicated) (Session'ları RAM'de saklıyor)
- `File system` persistence
- `JDBC` persistence
- Cookie-based session persistence:
  
  - cookie desteklemeyen client'lar için 'URL Rewriting' yapılıyor.
  - tüm bilgiler `JWT`'teki gibi token'da saklanıyor. Sunucu tarafta token saklanmıyor.
  - Sadece `Basic Access Authentication` destekleniyor.

Farklı clusterlardaki suncuların birbirleri ile session paylaşımı için sunulanlar:

- In-memory replication (RAM'de session'ları tutup, diğer data center'daki makine ile sürekli sync kalıyor)
- JDBC-based persistence ('In-memory replication' ile aynı. tek farklı RAM yerine DB kullanması)
- Coherence*Web

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 Spring security modülleri

- `Spring-security-core.jar`
  - `org.springframework.security.core`
  - `org.springframework.security.access`
  - `org.springframework.security.authentication`
  - `org.springframework.security.provisioning`

    Yeni kullanıcı oluşturmak, Kullanıcıyı silmek, Kullanıcının şifresini değiştirmek, Kullanıcıya rol ve yetki atamak gibi işlemler için API sunar.

- `Spring-security-web.jar`

  spign security normalde sadece metod security'yi sunar. fakat bu paket, URL based servlet control. filter'lar buranın içinde.

- `Spring-security-ldap.jar`

- `Spring-security-oauth2-core.jar`

- `Spring-security-oauth2-client.jar`

  client tarafta Java uygulaması varsa bu client kullanılabilir.

- `spring-security-oauth2-authorization-server`

  token üretme HTTP API'lerini hazır sunar.

- `spring-security-oauth2-resource-server`

  gelen token'ı valide etmek için HTTP API sunar.

- ve diğer modüller

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

### 📌📌 Session-based Authentication vs Token-based Authentication

başlıktakiler genel pattern'lerdir. `opaque` vs `JWT` metodları, bu başlıktakiler için birer implementasyondur.

`JavaEE` ve `Spring`'de bu session ID default olarak `JsessionID` header'ında tutulur.

Diğer Session-based Authentication token örnekleri:

- `PHPSESSID` (`PHP`)
- `CFID` and `CFTOKEN` (`ColdFusion`)
- `ASP.NET_SessionId` (`ASP .NET`)

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

### 📌📌 Subject vs Principal vs User vs realm vs credentials

Bilişim güvenliği dünyasında;

- subject; bir objeye erişmek için izin isteyen yazılım parçasıdır. web tarayıcısı, thread, process, birer subject'tir.

- Principal: identifiable attribute of the subject. like: username, social security number, user ID... kaynak: https://shiro.apache.org/terminology.html title: "Principal".

- Realm: A Realm is a component that can access application-specific security data such as users, roles, and permissions. kaynak: https://shiro.apache.org/terminology.html title: "Realm".

- credentials: A credential contains information used to authenticate the subject to services.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

### 📌📌 SecurityContext

ilgili thread'deki kullanıcının (🟡)  `Authentication` objesini tutar saklar.

### 📌📌 SecurityContextHolder

`SecurityContext`'e direk erişim tavsiye edilmez. `SecurityContextHolder` aracılığı ile erişebiliriz.

herhangi bir satırda şunu yapabiliriz:

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();

auth.getPrincipal();
```

### 📌📌 Authentication metotları

- `getCredentials`: o andaki isteği yapan user'ın credential'i döndürür. credential tam olarak şu demek: kullanıcının login olabilmesi için kullandığı token/şifre veya bunların kombinasyonlarının tutulduğu objedir. Bu metot kullanıcı kimliği onaylandıktan sonra boş dönüş yapabiliyor. bu tamamen güvenliği arttırmak için yapılan tercihi bir tekniktir.

- `getDetails`: o andaki isteği yapan hakkında ekstra bilgiler içerir: örnek: `IP`.

- `getPrincipal`: o andaki isteği yapanın hesabı ile ilgili bilgileri içerir. örnek: username, password, roles, email. dönüş değeri object'tir. bazı case'lerde `org.springframework.security.core.userdetails.UserDetails` arayüzinin instance'ını döndürebilir.

- `isAuthenticated`: isteği yapan kullanıcının token'ının onaylanmış olup olmadığı (login olup olmadığı)

- `setAuthenticated`

- `getAuthorities`: `GrantedAuthority`'den implemente etmiş obje listesi döner. Her `GrantedAuthority` bir işlemin yetkisini ifade eder. örnek: `READ_AUTHORITY`, `WRITE_PRIVILEGE`.

### 📌📌 role vs GrantedAuthority

Her role bir GrantedAuthority kümesidir. Yazılımcı; role listesi verildiğinde GrantedAuthority listesi dönen bir metot sunmalıdır. Bunu da UserDetails.getAuthorities() metodunu implemente ederek yapmalıdır.

### 📌📌 configure metodu içeriği

```java
@Override
protected void configure(HttpSecurity http) throws Exception {

         // hepsini bir arada yazmamak için metotlara bölüp
         // gruplandırmış olduk
         csrf(http);
         login(http);
         logout(http);
         exceptionHandling(http);
         authorizeRequests(http);
}

protected void csrf(HttpSecurity http) throws Exception {

    http
    .csrf().enable();
    /* banka sitemiz olsun. Kullanıcı login oldu ve logout olmadan başka siteye gitti (X sitesi). X kendi içinde bizim bankamıza istek yapabilir. İstek yaparken cookie'yi barındıramayacağı için (çünkü JSESSIONID yada Session-ID bankamıza ait domain spesifik cookie'ye bağlı saklanıyor) isteği geçersiz olacaktır. fakat cookie'ler her zaman %100 güven sağlayamıyor. bazen farklı sitelerce yada web tarayıcısı dışından da çekilebiliyor. örnek:

    - kötü niyetli web tarayıcı eklentileri ve bug'ları
    - web tarayıcı bug'ları
    - `OS`'ta kurulu native uygulamanın web tarayıcısından cookie'leri çekmesi
    - X sitesi iframe içinde bankamızı açar ve üzerinde CSS işlemleri ile bir button'una basmamızı sağlayabilir...

    gibi açıklarla cookie çalınabiliyor veya cookie bir şekilde kullanılarak adımıza request atılabiliyor.

    bu durumu engellemek için Spring'in çözümü var. bu çözümde her istek için için sunucu tarafta o anda random bir token üretiliyor. buna csrf-token deniliyor. token client tarafa yollanıyor ve cookie'de saklanmıyor. direk sayfaya gömülü oluyor. bu değeri yazılımcının client tarafta her istekte yollaması gerekiyor. burada yazılımcının da bir şey yapmasına gerek kalmıyor her form alanının içine otomatik Spring hidden-input olarak bu değeri sokuyor eğer sayfa JSP/JSF ise. fakat JS olan sayfalar için iş yazılımcının kendisine düşüyor.
    */
}

protected void login(HttpSecurity http) throws Exception {

  http
  .formLogin() // cookie based form login için gerekli ayarlar

          .loginPage("/login")
          //web sayfası olarak login formunun olduğu sayfa URL'si

          .loginProcessingUrl("/loginservice")
          // /login formu ve diğer login olmak isteyenler buraya istek yapacaklar

          .failureUrl("/loginfailed")
          //login işlemi başarısız olursa, login HTTP isteği buraya yönlendirilir (redirection)

          .successHandler(authenticationSuccessHandler)
          //success işlemleri event'lerinin tanımlamaları

          .failureHandler(authenticationFailureHandler);
          //fail işlemleri event'lerinin tanımlamaları

    // .formLogin(withDefaults());
    // Spring will generate a default login page for us.
}

protected void logout(HttpSecurity http) throws Exception {

  http
      .logout()
      //logout config ayarları

          .logoutUrl("/logout")
          // default: /logout

          .logoutSuccessUrl("/my/index")
          // default: /login?logout

          .logoutSuccessHandler(logoutSuccessHandler)
          // Eğer bu set edilmiş ise logoutSuccessUrl ignore edilir

          .addLogoutHandler(logoutHandler)

          .deleteCookies("JSESSIONID");
          // auto olarak silinmesi istenen cookie'ler
}

protected void exceptionHandling(HttpSecurity http) throws Exception {

  http
     .exceptionHandling()
          .authenticationEntryPoint(new Http403ForbiddenEntryPoint());
          //when someone try to access a URL which is not pemitted
}

protected void authorizeRequests(HttpSecurity http) throws Exception {

  http.
     authorizeRequests()

          .MVCMatchers("/login/impersonate*").hasRole(ADMIN_ROLE)
          // only ADMIN_ROLE users can access these URLs

          .MVCMatchers("/login/anotherpage*").hasAuthority(USER_ROLE_1)

          .MVCMatchers("/logout/impersonate*").authenticated()
          // any authenticated user can  access these URLs

          .MVCMatchers("/**").permitAll();
          // allow all (even anonym) users can access these URL's.
          // MVCMatchers("/**") yerine anyRequest()'de kullanılabilir.

          //not: buradaki config'lerde MVCMatchers yerine antMatchers kullanılabilir. fakat MVC request'i ise MVC tercih edilmelidir.

          //not: MVCMatchers("/**") kısmı, authorizeRequester() 'ın her zaman sonunda çağrılmalıdır. çünkü authorizeRequests() kısmı URL'leri spesifikten genele doğru bir sıra ile ayarlanmalıdır. farklı bir örnek:
          .antMatchers("/auth/admin/*").hasAuthority("ADMIN")
          .antMatchers("/auth/*").hasAnyAuthority("ADMIN", "USER")
}
```

## 📌 Spring security örnek kod

```java
@Service

public class CustomAuthenticationManager implements AuthenticationManager {

 @Override
 public Authentication authenticate(Authentication authentication) throws AuthenticationException {

      //authentication nesnesi otomatik dolduruldu Spring tarafından. içinde user'ın login olmaya çalışırken yaptığı istekteki bilgiler var.

      // Aşağıda username string'i kullanıcının formdan gönderdiği "username" alanıdır.

      // password ise password alanıdır.

      String username = authentication.getPrincipal() + "";

      String password = authentication.getCredentials() + "";

      // fetch from database

      // User user = dbCOnnection.fetch(username);

      // check password

      //get roles of user

      List<GrantedAuthority> grantedAuths = new ArrayList<>();

      grantedAuths.add(new SimpleGrantedAuthority("ROLE_USER"));

      if(username.equals("ahmet")) {

          throw new AuthenticationException("Engellenmiş/bloke kullanıcı");

          //eğer throw edilmeyip null döndürülürse, Spring bir sonraki auth-provider ile işlem yapmaya çalışacaktır.
    }

     return new UsernamePasswordAuthenticationToken(username, password, grantedAuths);
     //bu constructor'ın içinde "super.setAuthenticated(true);" satırı mevcut.
 }
}
```

authenticate metodundan dönen Authentication instance'ı artık o kullanıcın principal ve credentials'ini tutuyor ve her tarafta bu objelere erişebiliyoruz. principal ve credentials birer Java obje sınıfıdır. dolayısı ile buralarda istediğimiz her şeyi tutabiliriz.

CustomAuthenticationManager'ı Spring'e kullanmasını belirtmeliyiz:

```java
@EnableWebSecurity //bu satır zaten vardı

public class SecurityConfig extends WebSecurityConfigurerAdapter { //bu satır zaten vardı

  @Autowired
  private CustomAuthenticationProvider authProvider;

  @Override
  protected void configure(AuthenticationManagerBuilder auth) throws Exception {

         auth.authenticationProvider(authProvider);
 }
}
```

## 📌 AuthenticationException

AuthenticationException fırlatılacak olan sınıftır. BUnun birçok türevi vardır. Fakat tüm exception'lar sadece string error'u döndürür. farklı bir parametre eklemek istersek ya bu string alanına bir JSON yazmamız gerekecek yada daha sonraki aşamalarda devreye girecek kod bloklarına yeni kodlar eklememiz gerekecek.

AuthenticationException'dan türemiş bazı sınıflar: AccountStatusException, AccountExpiredException, DisabledException, LockedException, BadCredentialsException, UserNameNotFoundException

## 📌 client taraftan login isteğinde username vs password haricinde değer yollama

Authenticate metodu sadece Authentication parametresi alır. "Authentication metotları" başlığına bakılırsa görüleceği credential, details ve principal birer objedir. yani custom bir Authentication nesnesi yaratıp buraya request parameter'ları ekleyebiliriz. bunun için bir filter eklememiz gerekli:

Security config sınıfına bunlar eklenmelidir:

```java
@Override // burası zaten olmalı
protected void configure(HttpSecurity http) throws Exception {  //burası zaten olmalı

    http // burası zaten olmalı
      .addFilter(authenticationFilter())

    doOtherThingsHere();

    // addFilter yerine addFilterBefore, addFilterAfter gibi metotlar da mevcut.
}

public MySimpleFilter authenticationFilter() throws Exception {

    MySimpleFilter filter = new MySimpleFilter();
    filter.setAuthenticationManager(authenticationManagerBean());
    return filter;

}
```

Aynı zamanda filter sınıfımızı tanımlayalım:

```java
public class MySimpleFilter extends GenericFilterBean {

  public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)

    throws IOException, ServletException {
      // get params from request
      // and create token object to pass to next filter or auth-provider
      UsernamePasswordAuthenticationToken token = thisIsNotImportantForThisExample();
      chain.doFilter(req, res);
  }
}
```

Yukarıdaki UsernamePasswordAuthenticationToken nesnemizi custom bir obje yaparız ve kendi custom-auth-provider'ımızı da cast ederek kullanabiliriz.

GenericFilterBean'dan türemiş birçok hazır sınıf mevcuttur.

Eğer MySimpleFilter içinde:

```java
token.setAuthenticated = true;
SecurityContextHolder.getContext().setAuthentication(token);
```

yapıp o session'daki user'ın kimliğini doğrularsak, o istek için auth-provider kodu çalışmayacaktır.

Filter'lar, user login olmuşsa bile her istekte çalışır. auth-provider'a sadece login olmamışsa yönlendirilir.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 forward vs redirect

HTTP isteklerinde forward; sunucuya gelen isteği farklı bir yere yönlendirir. bunu yaparken client'ın bu yönlendirmeden hiçbir haberi olmaz. oysa redirect'te, client'a 30x kodunda response dönülür. aynı response'ta client'ın yapması gereken yeni isteğin nereye olacağı bilgisi de dönülür. burada client ikinci isteği yapar. web tarayıcıları bu isteği otomatik (son kullanıcıya sormadan yapar).

forward vs redirect birçok yerde kullanılan metot isimleridir. örnek:

- response.sendRedirect("login.jsp");

- request.getRequestDispatcher("login.jsp").forward(request, response);

Dispatch Türkçe kelime anlamı: sevk etmek. yazılım dünyasında metoda/fonksiyona mesaj(parametre) yollama(sevk etme) anlamında kullanılır.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •