# Authentication Configuration
- Register the JWT authentication scheme.
    - Set the JWT Authentication scheme as default scheme
    
    ```csharp
    builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme);
    ```
    
- Set the token validation configuration. This will be used to decrypt the token generated.
    - **Validate Issuer**: Controls if the issuer will be validated during token validation. It helps to reduce forwarding attacks that occurs when an non accepted provider forward a token to an accepted provider.
    - **Validate Audience**: It helps reduce forwarded attacks. A forwarded token will contain the audience of the original site.
    - **Validate Issuer Sign Key**:  Validate security key in a token.
    - **Clock Skew**: This is setting used for token expiration. If the clock skew is set to zero. If we have two servers, the token will expire at the same time
    - **Issuer Signing Key**: Security Key that is used for signature validation. use the same security key when generating the token.

     ```csharp
        options.TokenValidationParameters = new TokenValidationParameters
       {
         ValidateIssuer = false,
         ValidateAudience = false,
         ValidateIssuerSigningKey = true,
         ClockSkew = TimeSpan.Zero,
         IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(tokenSecret))
       };
    ```

- **Result**

  ```csharp
    builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer(options =>
    {
     options.TokenValidationParameters = new TokenValidationParameters
      {
        ValidateIssuer = false,
        ValidateAudience = false,
        ValidateIssuerSigningKey = true,
        ClockSkew = TimeSpan.Zero,
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(tokenSecret))
      };
   });
  ```

- Register the Authentication middleware. This will invoke the actions to validate the token.
  ```
  app.UseAuthentication();
  ```