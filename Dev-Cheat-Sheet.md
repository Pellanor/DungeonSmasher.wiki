This page is for me to keep track of any bits of information I may want to hang on to for future reference.

## Git
Delete remote branch: _git push origin --delete <branchName>_

## Unreal Engine
If you want access to a UProperty in blueprints be sure to set it as BlueprintReadWrite.

TSubclassOf<V> Only works for classes, not references to an instance of the class.

When making a projectile, the collision sphere needs to be the root component for collisions to be detected properly.

**=== Critical error: === Assertion failed: InterfaceGeneratedBodyLine > 0** - This occurs when you're missing GENERATED_UINTERFACE_BODY() in your UInterface. I ran into this because I was using UInterface in combination with GENERATED_IINTERFACE_BODY() when I should have been using IInterface.

## Python
Python Eggs: ~~~Run _easy_install somepackage.egg_ in windows powershell~~~ Don't use eggs, use Wheels instead. http://stackoverflow.com/questions/3220404/why-use-pip-over-easy-install