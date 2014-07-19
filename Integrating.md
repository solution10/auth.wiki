Integrating Solution10\Auth isn't hard, but it's not a plug-and-play experience.

Don't worry, we'll guide you through it.

## How Auth integrates

Auth is able to fit so nicely in any other framework due to it's use of Delegates.

A Delegate is a class that another class calls upon to do a task that it doesn't know
how to perform. You could say it delegates a piece of work to another object and then
just handles the result.

To get Auth working correctly, you'll need to implement at least one delegate, and
perhaps two.

## Solution10\Auth\SessionDelegate

The SessionDelegate is responsible for storing "Session" information. This is info that
should persist between page views, but does not require permanent storage. It holds state.

99% of the time in PHP, we use the $_SESSION superglobal to handle this duty. If you're ok
with this, you're in luck! Auth comes with a $_SESSION wrapper already and you can skip
this section!

If you don't want to use $_SESSION directly (or at all), keep reading.

We're going to use the provided $_SESSION wrapper as an example. Open up
src/Solution10/Auth/Driver/Session.php

The first thing to notice is that this implements SessionDelegate

    class Session implements SessionDelegate

Your SessionDelegate will need to do the same, otherwise you'll get fatal errors.

We then have to implement three functions to handle the various state operations:

    public function authRead($instance_name);
    public function authWrite($instance_name, $auth_data);
    public function authDelete($instance_name);

These are self-explanatory; reading, writing and deleting from the Session store.

You'll be asked to write the users ID into this storage, so make sure your Delegate's
data store can handle that.

You're probably wondering about that $instance_name variable right? Solution10\Auth
allows you to have multiple, totally different authentication systems running in parallel
with each other, so when reading/writing data, you need to know the name of the instance
that's asked for this operation. To learn more about the multiple instances, [read these
docs](Instances.md).

## Solution10\Auth\StorageDelegate

The storage delegate handles the loading and saving of User data. Your data store could be
anything, a database, flat files, a REST service, whatever; as long as you implement this
Delegate correctly, Auth will work.

Auth does not provide a StorageDelegate out of the box. The reason is simple; I don't know
your system, nor do I want to impose on your application design. I'll let you handle this bit.

