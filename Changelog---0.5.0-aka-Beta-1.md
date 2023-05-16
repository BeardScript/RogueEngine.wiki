This new update includes some very important changes. Between them, the most important of them are the new services available on request with a license. I'll give temporary trial licenses for free until the payments workflow is released.

## Licenses

Rogue engine will now have subscription licenses to access premium services. I'm still figuring this out so your feedback is much appreciated. For that purpose, I'm giving away temporary free access on request, subject to availability.

You can request access [here](https://0mrpn6m4opu.typeform.com/to/zXhBhidJ).

### Account roles and permissions

From the dashboard you can assign seats to your license, even remove yourself and add someone else as the seat holder to your account. Ideal for companies where you can have a company account and assign yourself a seat with the role of admin. You can create multiple custom roles and assign them to seat holders.

### User Dashboard

There's now a user dashboard at [rogueengine.io/dashboard](https://rogueengine.io/dashboard). You can manage license related stuff from there. That's where the account settings will be later as well.

## Services

### App Hosting

Now you can publish your build straight from the editor in a few clicks. You'll get a link like this one [play.rogueengine.io/BeardScript/Arkanoid](https://play.rogueengine.io/BeardScript/Arkanoid). You can make them public or private to be accessed only by yourself or members of your organization with a certain role.

### Private Packages.

Now you can create your own packages like the ones in the marketplace for your organization. Say, you create a few components for an FPS game, you can turn them into a package that you and your team can install directly in your projects. This is great for collaborating with team members who can't use git, and/or as a companion to git.

## Important changes to Packages

### Package Dependencies

Besides npm dependencies, now you can also add other packages as dependencies which will get installed automatically alongside the requested package.

### Packages nested under `username`

Packages are now nested under `Assets/rogue_pacakges/YourUsername/packageIdentifier` were previously they would be directly under `Assets/rogue_packages`. Keep that in mind, as you might need to fix imports referencing files from a package.

### Standardised Package import paths

You can (and should) now use the standard import prefix `@RE` for paths:

```ts
// Before
import MyComponent from '../../rogue_packages/MyUsername/packageIdentidier/MyComponent.re';

// Now
import MyComponent from '@RE/MyUsername/packageIdentidier/MyComponent.re';
```

## Editor

### New Initial Screen

The initial screen has been revamped with new looks and a list with the most recent projects.

### Editor Log In

For the new services to work, the editor requires log in. You can still use it as a guest. No services though.

### In Editor Marketplace

The marketplace, the centralized way to download and create private and public packages is now integrated within the editor, instead of being a secondary window opening on the side. This, as you'll notice, brings a much better user experience throughout.

### Draco Loader

The draco loader has been added both for loading `.drc` files and also compressed `.glb` files as you would with any other 3D file. Just drag and drop them in your scene or hierarchy.

### Open Editor with latest opened scene

Now, when you re-open the editor, it'll remember the last scene you were working on and take you back to it.

### New Asset Manager

The Asset Manager is no longer a tab on the right panel. You can find it as a dialog under `Window/Asset Manager` and you'll notice it's changed a bit in looks. It has a search box now to easily find your "loadable" assets and easily drag/drop them in your Scene, Hierarchy or Inspector fields. This is a massive improvement from having to navigate folders looking for that one file.

### Help menu

There's now a help menu which has a few useful links.

### UI Issues with Hierarchy

There was an issue with the layout of objects in the hierarchy, that made them shift their position. This has now been fixed.

### Freezes Updating Nested Prefabs

There was an issue where updating nested prefabs would freeze the editor. This should now been fixed.
