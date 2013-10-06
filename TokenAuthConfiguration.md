The WebAPI Token Auth Bootstrap allow you to configure it to your own needs, using the static `TokenAuthConfiguration` class at your `Application_Start()` at `Global.asax` file.

**    `TokenAuthConfiguration` Class Properties:**

        public static List<ITokenFetcher> TokenFetchers { get; set; }
        public static ITokenProvider TokenProvider { get; set; }
        public static IDataFetcher UserFetcher { get; set; }
        public static ITokenStorage TokenStorage { get; set; }

        public static Dictionary<string, string> UnauthorizedMessageResponse { get; set; }
        public static string TokenName { get; set; }
        public static string UserCookieName { get; set; }
        public static object RolePropertyName { get; set; }