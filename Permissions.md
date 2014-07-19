Solution10\Auth contains a flexible and powerful permissions model.

You can define broad access control groups called "Packages" and for mis-behaving users
you can also override specific permissions.

But more on that later. Let's start with the basics.

## Defining Access with Packages

Let's have a look at a basic Package:

```php

use Solution10\Auth\Package;

class DefaultPackage extends Package
{
    public function init()
    {
        $this
            ->precedence(1)
            ->addRule('login', true)
            ->addRules(
                array(
                    'postTopics'    => true,
                    'postStickies'  => false,
                )
            )
            ->addCallback('editPost', array($this, 'editPost'))
            ->addCallbacks(
                array(
                    'privateMessage'    => __NAMESPACE__ . '\Package::privateMessage',
                    'lockTopic'         => function ($user, $topic) {
                        return $thisUser->isAdmin();
                    }
                )
            );
    }

    public function name()
    {
        return 'DefaultPackage';
    }

    public function editPost(UserRepresentation $user, $post)
    {
        // You could check that user->id matches the post->user->id but I'm mean:
        return false;
    }

    public static function privateMessage(UserRepresentation $user)
    {
        // msg me plz
        return true;
    }
}
```

Phew, there's kind of a lot there! Let's walk through it step by step:

### The init() function

init() is where a package defines it's permissions. You can define permissions in one of two ways:
rules and callbacks. It also defines Precedence.

### Rules
Rules are straight yes/no decisions. In our above Package, a user with this package can login,
they can postTopics but they cannot postStickies.

### Callbacks
Callbacks are for permission decisions that are contextual, or need more info to make the decision.
Take editing a post on a forum. Only the person who wrote the post should be able to edit it,
so you could pass in the post you want to check.

Anything PHP considers 'callable' can be used as a Callback.

Callbacks **always** get the user we're checking for as their first argument (notice the UserRepresentation
type hints on editPost() and privateMessage() above?). Anything else you pass gets handed as-is to the
callback!

Your callbacks **must** return a boolean. They **must not** throw exceptions.

## Adding a Package to a User

Sweet, so we have our awesome package, how do we add it to a user?

Like so:

```php
$user = new UserImplementingUserRepresentation();
$defaultPackage = new DefaultPackage();

$auth->addPackageToUser($user->id(), $defaultPackage);
```

Notice we only pass the ID of the user we want to add? This is so you can quickly and lightly add
packages to multiple users without needing to do full DB lookups for them. Auth cares about your
performance!

## Asking for Permission

So now we have a user with the DefaultPackage. How can we check that they can do stuff?

```php
if ($auth->can('login')) {
    echo 'Yep, this user can login!';
}
```

The can() function uses the name you defined in init() to check the permissions of the user.

You can also check the permission of *any* user with userCan():

```php
if ($auth->userCan(27, 'login')) {
    echo 'User 27 can login too!';
}
```

Using callbacks is done in the same way, just pass an array of args afterwards:

```php
if ($auth->can('editPost', [$post]) {
    echo 'User can edit this post';
}

if ($auth->userCan(27, 'privateMessage') === false) {
    echo 'User 27 can\'t send private messages.';
}
```

## Multiple Packages (Precedence)

That explains the rules and callbacks, but what is that Precedence function?

Well, Users can have multiple packages attached to them, and Packages can overwrite
each others access control.

Consider the following:

```php

class BasicPackage extends Package
{
    public function init()
    {
        $this
            ->precedence(1)
            ->addRule('login', true)
            ->addRule('lockTopics', false);
    }
}

class AdminPackage extends Package
{
    public function init()
    {
        $this
            ->precedence(10)
            ->addRule('lockTopics', true);
    }
}

$auth->addPackageToUser(1, new BasicPackage());
$auth->addPackageToUser(1, new AdminPackage());
```

Precedence allows us to do a form on inheritance between packages without
needing to subclass.

The AdminPackage has a **higher precedence** and so it over-writes the lockTopics permission
to be true, therefore User 1 **can** 'lockTopics'.

Since AdminPackage doesn't change the 'login' permission, it bubbles up from the BasicPackage,
meaning that User 1 **can** 'login'.

**Design your packages so no two have the same precedence!**

Rules and callbacks can both be over-written and they can "jump type" as well. What we mean
by that is what was a callback on a lower package can become a rule on a higher package.

This sounds confusing, so let's see an example:

```php
class BasicPackage extends Package
{
    public function init()
    {
        $this
            ->precedence(1)
            ->addCallback('editPost', function (UserRepresentation $user, $post) {
                return $user->id() === $post->user->id();
            });
    }
}

class AdminPackage extends Package
{
    public function init()
    {
        $this
            ->precedence(10)
            ->addRule('editPost', true);
    }
}
```

OK, this API is bonkers. I need to refactor addRule(s) and addCallback(s) to both use the same
data structure and setting function. brb.