# Basic usage of controllers

We're using a framework that routes all the HTTP requests to a specified classes called Controllers.

It works a lot like servlets, you have access to request and response objects inside the controller (so you can set attributes for JSP or sessions), but the methods called aren't divided by GET and POST method as is in normal Servlets.

To create new HTTP endpoints (pages) you have to create new Controllers and methods that match following pattern:

/[controller][/method][/number]

So for example, if I want a page with this URL: /carport/edit/1
you would create a `CarportController` and `edit(Integer id)` method with integer argument where the "id" is 1 in this case.

If the name of a Controller isn't specified DefaultController is called
If the name of a method isn't specified index() method is called.

Examples:

* `/carport -> CarportController.index()` OR `DefaultController.carport()` (where the DefaultController is tried first so if `DefaultController.carport() `exists it will be called over `CarportController.index()`)

* `/ -> DefaultController.index()`

* `/carport/add -> CaportController.add()`


# Advanced routing

To understand why are the controllers called in the first place look into our [RequestDispatcher](https://github.com/Ejdems666/CarPort/blob/master/src/main/java/org/cba/servlet/RequestDispatcher.java) Servlet.

Inside you have a router that takes any number of routes containing a [regular expression](https://www.tutorialspoint.com/java/java_regular_expressions.htm) pattern by which we match the called url:

                new Route("(?<method>[a-z\\-]+)?(?<int0>/\\d+)?","Default","index"),

                new Route("(?<controller>[a-z\\-]+)(?<method>/[a-z\\-]+)?(?<int0>/\\d+)?","Default","index")

It may look complex but it's actually quite simple.

The `(?<method>)` is just a way to mark a group of matched characters and the `[a-z\\-]+` is the pattern that we are looking for (lower cased characters a-z or "-" and the "+" means one or more of these characters). If there is a "?" after the ")" it means that the group is optional.
`\\d+` means any number and again more than one character.

That said this pattern will match following URLs:
* /method-name/1
* /method-name
* /

To clarify, inside the router the starting "/" is subtracted from the URL string so that's why you can't see it in the route pattern.

Now the second route is basically the same thing only difference is that there is a controller group meaning that you can match these URLs:
* /controller-name/method-name/1
* /controller-name/1 
* /controller-name

Notice that this route won't match just "/" because the first group `(?<controller>[a-z\\-]+)` doesn't have a "?" at the end, so there must be at least one character in the URL for the route to match.
**But** since the router takes one route at a time "/" will always be matched by the first route, so it's not necessary to check it 2 times. 

You can have multiple parameters, which is the reason for "0" inside "<int0>". naturally, second parameter group would have number 1. This will be probably fixed in future version of the FW.

## String method parameters

It is also possible to have string parameters for called methods. However this might conflict the generic routes, so it's important to think about the order in which you pass routes to the router.

Having a route like this:

`new Route("carport/(?<method>[a-z\\-]+)/(?<string0>\\w+)","Carport","index")`

would work like this:

* /carport/edit/some-carport-label -> CarportController.add("some-carport-label")
* /carport/detail/some-carport-label -> CarportController.detail("some-carport-label")

## Custom URLs

You may notice that the routes also contains 2 other arguments after the pattern `"Default","index"`
This states the default names for Controller and method if they are not present in the URL.
So technically if you wanted you can change the "index" or "Default" to something else, but since it would break a lot of pages don't do that :).

What this enables you though is to make custom URLs for custom Controller and method names.

For instance if you make a route like this:

`new Route("custom-url","Custom","methodOfAnyName")`

and put it in front of all the general routes (so it would be able to match before the general ones) the router would work like this:

`/custom-URL -> CustomController.methodOfAnyName()`

## packages

If you want to go super deep (but it probably won't be necessary for the sake of this project) you can also organize controllers to sub packages inside the controller package by adding a third argument to the route.

`new Route("custom-url","Custom","methodOfAnyName","custom")`

would work like this:

`/custom-url -> custom.CustomController.methodOfAnyName()`

The name of the package can also be generic:

`new Route("(?<module>[a-z]+)(?<controller>/[a-z\\-]+)(?<method>/[a-z\\-]+)?", "Default", "index")`

Would work like this:

`/package/controller-name/method-name -> package.ControllerNameController.methodName()`

and so on...







