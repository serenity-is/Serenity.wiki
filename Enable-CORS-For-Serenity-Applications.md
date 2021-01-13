```cs
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddAntiforgery(options => options.HeaderName = "X-CSRF-TOKEN");
            //add following code for enabling cors to the project
            services.AddCors(options =>
            {
                options.AddPolicy("AllowAllOrigin",
                    builder => builder.AllowAnyOrigin());
            });
            // code ends here
            services.AddMvc(options =>
            {
                //options.Filters.Add(new AutoValidateAntiforgeryTokenAttribute());
                };
            });
            // ...
            // ...

        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            // ...
            // ...
            app.UseDynamicScripts();
            // use CORS here
            app.UseCors("AllowAllOrigin");
            app.UseMvc(routes =>`
            {
            });
            // ....
```