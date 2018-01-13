Underneath the covers the [role authorization](Role-Based-Authorization) and [claims authorization](Claims-Based-Authorization) make use of a requirement, a handler for the requirement and a pre-configured policy. These building blocks allow you to express authorization evaluations in code, allowing for a richer, reusable, and easily testable authorization structure. 

An authorization policy is made up of one or more requirements and registered at application startup as part of the Authorization middleware configuration, which normally takes part in `Configure(IAppBuilder app)` in the *Startup.cs* file.

```c#
 public void Configure(IAppBuilder app)
 {
     app.UseAuthorization(options =>
     {
         options.AddPolicy("Over21",
                           policy => policy.Requirements.Add(new MinimumAgeRequirement(21)));
     }
 });
```

Here you can see an "Over21" policy is created with a single requirement, that of a minimum age, which is passed as a parameter to the requirement.

Policies are applied using the `ResourceAuthorize` attribute simply by specifying the policy name, for example

```c#
  [ResourceAuthorize(Policy="Over21")]
  public class AlcoholPurchaseRequirementsController : Controller
  {  
      public ActionResult Login()
      {      
      }

      public ActionResult Logout()
      {      
      }
  }
```

### Requirements
An authorization requirement is a collection of data parameters that a policy can use to evaluate the current user principal. In our Minimum Age policy the requirement we have a single parameter, the minimum age. A requirement must implement the `IAuthorizationRequirement` interface. A parameterized minimum age requirement might be implemented as follows;

```c#
 public class MinimumAgeRequirement : IAuthorizationRequirement
 {
     public MinimumAgeRequirement(int age)
     {
         MinimumAge = age;
     }

     protected int MinimumAge { get; set; }
 }
```
A requirement doesn't have to have data or properties.

### Authorization Handlers
An authorization handler is responsible for evaluating any properties of a requirement and evaluate them against a provided `AuthorizationHandlerContext` to determine if authorization is allowed. A requirement can have multiple handlers. Handlers must inherit `AuthorizationHandler<T>` where T is the requirement they handle. 

Our minimum age handler might look like this:

```c#
 public class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
 {
     protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, MinimumAgeRequirement requirement)
     {
         if (!context.User.HasClaim(c => c.Type == ClaimTypes.DateOfBirth 
	         && c.Issuer == "https://contoso.com"))
         {
             return;
         }

         var dateOfBirth = Convert.ToDateTime(context.User.FindFirst(
             c => c.Type == ClaimTypes.DateOfBirth && c.Issuer == "http://contoso.com").Value);

         int calculatedAge = DateTime.Today.Year - dateOfBirth.Year;
         if (dateOfBirth > DateTime.Today.AddYears(-calculatedAge))
         {
             calculatedAge--;
         }

         if (calculatedAge >= requirement.MinimumAge)
         {
             context.Succeed(requirement);
         }

         return Task.CompletedTask;
     }
 }
```

In the code above we first look to see if the current user principal has a date of birth claim which has been issued by an Issuer we know and trust. If the claim is missing we can't authorize so we return. If we have a claim, we figure out how old the user is, and if they meet the minimum age passed in by the requirement then authorization has been successful. Once authorization is successful we call `context.Succeed()` passing in the requirement that has been successful as a parameter.

Handlers must be added by injecting into the `IAuthorizationService` dependency during configuration, which can most easily be done by using the `DefaultAuthorizationService` class.  For example;

```c#
 public void ConfigureServices(IServiceCollection services)
 {
     app.UseAuthorization(options =>
     {
         options.AddPolicy("Over21", 
                           policy => policy.Requirements.Add(new MinimumAgeRequirement(21)));
         
         var handlers = new IAuthorizationHandler[] {new EmployeeNumber2Handler()};
         options.DependenciesFactory = new DefaultAuthorizationDependenciesFactory(handlers);
     });
 }
```

Each handler is added to the services collection by using `var handlers = new IAuthorizationHandler[] { new YourHandlerClass() };` and passing your `handlers` object to the `DefaultAuthorizationDependenciesFactory` constructor.

### What should a handler return?
You can see in our handler example that the `Handle()` method has no return value, so how do we indicate success or failure?

* A handler indicates success by calling `context.Succeed(IAuthorizationRequirement requirement)`, passing the requirement that has been successfully validated.
* A handler does not need to handle failures generally, as other handlers for the same requirement may succeed.
* In cases where you want to ensure failure even if other handlers for a requirement succeed, call `context.Fail()`. 
 
Regardless of what you call inside your handler all handlers for a requirement will be called when a policy requires the requirement. This allows requirements to have side effects, such as logging, which will always take place even if `context.Fail()` has been called in another handler.

### Why would I want multiple handlers for a requirement?
In cases where you want evaluation to be on an **OR** basis you implement multiple handlers for a single requirement. For example, Microsoft has doors which only open with key cards. If you leave your key card at home the receptionist prints a temporary sticker and opens the door for you. In this scenario you'd have a single requirement, *EnterBuilding*, but multiple handlers, each one examining a single requirement. 

```c#
 public class EnterBuildingRequirement : IAuthorizationRequirement
 {
 }

 public class BadgeEntryHandler : AuthorizationHandler<EnterBuildingRequirement>
 {
     protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, EnterBuildingRequirement requirement)
     {
         if (context.User.HasClaim(c => c.Type == ClaimTypes.BadgeId && 
                                        c.Issuer == "http://microsoftsecurity"))
         {
             context.Succeed(requirement);
         }

         return Task.CompletedTask;
     }
 }

 public class HasTemporaryStickerHandler : AuthorizationHandler<EnterBuildingRequirement>
 {
     protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, EnterBuildingRequirement requirement)
     {
         if (context.User.HasClaim(c => c.Type == ClaimTypes.TemporaryBadgeId && 
                                        c.Issuer == "http://microsoftsecurity"))
         {
             // We'd also check the expiration date on the sticker.
             context.Succeed(requirement);
         }

         return Task.CompletedTask;
     }
 }
```

Now, assuming both handlers are registered when a policy evaluates the EnterBuildingRequirement if either handler succeeds the policy evaluation will succeed.