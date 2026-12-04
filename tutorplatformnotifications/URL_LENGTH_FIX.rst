Ulmo notification URL length fix
================================

The ``openedx-dockerfile-post-git-checkout`` patch increases
``Notification.content_url`` to 2048 characters and adds the matching
``notifications.0010_alter_notification_content_url`` migration. This prevents
long ORA grade notification links from failing database writes.

The existing plugin patch loader registers this file automatically. The patch
is included in package distributions through ``MANIFEST.in``. Repeated
application is safe; incompatible source changes fail the image build.

Deployment
----------

With the updated plugin installed and enabled, regenerate the Tutor environment
and rebuild the Open edX image::

    tutor config save
    tutor images build openedx

Deploy the rebuilt image to the LMS, CMS, and workers using the environment's
normal deployment process. Run the notification migrations against that image
before retrying grading. For a local Tutor deployment::

    tutor local run lms ./manage.py lms migrate notifications

Development mounts
------------------

A bind-mounted platform checkout overrides the patched image source. A custom
``edx-platform`` build context can also bypass the code stage containing this
hook. Test with the image source and no such override, or apply the embedded
patch to an isolated development checkout. Rebuilding alone does not patch a
mounted checkout.

Upgrades
--------

This patch targets Ulmo's notification model and migration chain ending at
``0009_notification_push``. Review the migration graph on each platform upgrade,
including any upstream migration also depending on ``0009``. Once this migration
has been applied, preserve its history or provide an explicit migration
transition when adopting an upstream fix; do not simply delete it from deployed
images. This plugin does not run migrations during image builds or automatically
alter a database when loaded.
