This is a guide for how to add support for a streaming service to the extension. All code is in the [`anime-skip/player`](https://github.com/anime-skip/player) repo.

## Caveots

### Loading Timestamps

For the player to automatically find timestamps for an episode, the show and episode name must be discoverable on the root frame (top level html) or the iframe the player is injected into. 

You can still add support to websites without the show or episode name, just keep in mind that the player will not automatically find timestamps for the user.

### Websites that block the dev tools

Pirating websites like to block users from accessing the dev tools for some reason. It's something only sketchy websites do. But unfortunatly for us, that make them really hard to support.

I've created another tool that is used to grab the enter DOM from a website so you don't have to open dev tools. It's a little harder to find what you're looking for than the DOM inspector, but it gets the job done.

https://github.com/anime-skip/player/tree/main/packages/inspector

> See the README inside that folder if you can't use dev tools on the service you're adding support for

## Examples

If you just want to go right to the code, checkout the files in [`packages/web-extension/src/content-scripts/services`](https://github.com/anime-skip/player/tree/main/packages/web-extension/src/content-scripts/services). Each folder represents a different streaming service or version of a streaming service that the player supports.

Example PRs:

- [`zoro.to`](https://github.com/anime-skip/player/pull/237/files)

> Don't be scared by the massive line diffs lol, we have tests setup for using the actual services' HTML, they're not shown in the PR by default

## Steps

We're going to create a streaming service for `example.com`

### 1. Create new service folder

We need to create the required content script files for injecting the player into `example.com`. We'll talk more about each file as we implement them.

```bash
mkdir packages/web-extension/src/content-scripts/services/example
cd example

touch parent.ts
touch player.ts
touch player-overrides.scss
```

### 2. Add types

Since the project is typescript, we need to add a few existing types to ensure all service specific code continues working.

Inside `player/packages/web-extension/src/@types/types.d.ts`:

- Append `"example"` to the `Service` union
- Append `"Example"` to the `ServiceDisplayName` union

### 3. Implement `parent.ts`

This file will run in the root frame (top level HTML) of the website. All it does is listen to messages from the video player, but that is all abstracted away from this file using the `setupParent` method.

All you need to do is export a function that calls that method:

```ts
// packages/web-extension/src/content-scripts/services/example/parent.ts
import { loadedLog } from '~/common/utils/log';
import setupParent from '~/common/utils/setupParent';
import './player-overrides.scss';

export function initExampleParent() {
  loadedLog('content-scripts/services/example/parent.ts');

  setupParent('example', {
    getEpisodeInfo() {
      return {
        show: document.getElementById('show-name')?.textContent || undefined,
        name: document.getElementById('episode-name')?.textContent || undefined,
        season: document.getElementById('season-number')?.textContent || undefined,
        number: document.getElementById('number-in-season')?.textContent || undefined,
        absoluteNumber: document.getElementById('overall-number')?.textContent || undefined,
      };
    },
  });
}
```

The second argument of `setupParent` allows you to override the default behavior for parents. For example, `getEpisodeInfo` returns the episode info by querying the DOM. This implementation is quite contrived, real services usually combine fields or don't provide ids to them. See the other services for more complex examples.

Checkout the `setupParent` method for all possible overrides.

### 4. Implement `player.ts`

This file is injected to the root frame OR an iframe, whichever contains the `video` element playing the video. It is responsible for returning the player's global config for this service. Like `parent.ts`, most of the logic is abstracted away from this file via the `setupPlayerConfig` method.

```ts
import { loadedLog } from '~/common/utils/log';
import { setupPlayerConfig } from '~/common/utils/setup-player-config';

export function initExamplePlayer() {
  loadedLog('content-scripts/services/example/player.ts');

  return setupPlayerConfig('example', {
    serviceDisplayName: 'Example',
    getRootQuery: () => '#video-container',
    getVideoQuery: () => '#the-video',
  });
}
```

> These are the minimal options for `setupPlayerConfig`. Checkout the inline JS docs for information about all the options.

### 5. Define service URLs

We need to specify which URLs the player gets injected into. In `player/packages/web-extension/src/common/utils/compile-time-constants.ts`, add two URL patterns:

```ts
export enum ParentHosts {
  ...,
  // For example, if the user visits https://example.com/watch/{show-slub}/{episode-slug} to watch an episode
  EXAMPLE = "https://example.com/watch/*/*", // Or just "https://example.com/watch/*"
}

export enum PlayerHosts {
  ...,
  // The frame URL that player needs injected into
  // For example, if the player is in an iframe at: https://player.example.com/{video-id}
  EXAMPLE = "https://player.example.com/*",
  // Or if there is no iframe
  EXAMPLE = "https://example.com/watch/*/*"
}
```

> If you're familiar with chrome extensions, these enums are used at compile time to generate the `manifest.json`, so that's why we won't need to modify it

If you included a path in the `ParentHost` like we did, `/watch`, you'll also need to add the URL pattern without the subdomain to the `PAGE_ACTION_MATCHES` array:

```
export const PAGE_ACTION_MATCHES = ["https://example.com/*", ...];
```

This ensures the extension's action icon is activated (becomes colorful on Chrome, shows up on Firefox) when on the website, not just when you're watching a episode.

> Eventually I'd like auto-generate this list based on the `ParentHosts`, accepting PRs ;)

### 6. Inject scripts

Next, we need to consume our `setupExamplePlayer` and `initExampleParent` methods. Now that we have URL matchers setup, go to:

1. `packages/web-extension/src/content-scripts/parent.ts` and add our new parent to the `services` record:
   ```ts
   const services: Record<ParentHosts, () => void> = {
     ...,
     [ParentHosts.EXAMPLE]: initExampleParent,
   };
   ```
1. `packages/web-extension/src/content-scripts/player.ts` and add our new player to the `services` record:
   ```ts
   const services: Record<ParentHosts, () => void> = {
     ...,
     [PlayerHosts.EXAMPLE]: setupExamplePlayer,
   };
   ```

> Make sure you don't accidentally use `PlayerHosts` in `Parent.ts` or vise-versa

### 7. Test it out

Lets make sure everything is working!

```bash
cd packages/web-extension
pnpm start
```

> Windows WSL2 users, you'll have to follow this setup: https://github.com/aklinker1/vite-plugin-web-extension/pull/12

This will start the extension in watch mode and open a browser. Go to the service URL, and make sure the player is injected!

Now that we have the player injecting, you'll notice the old video player UI is still showing. That's what the `player-overrides.css` is for!

### 8. Override player CSS

You just need to add selectors that apply `display: none` to any element that is showing up that shouldn't be. We scope it inside `hide-for-anime-skip.<service-id>` so that they aren't applied when trying to access the existing player's settings (via the "Service settings" button).

```css
.hide-for-anime-skip.example,
.hide-for-anime-skip.example {
  #velocity-overlay-package,
  #velocity-controls-package {
    display: none !important;
  }
}
.example-episode-details,
.example-toolbar,
.example-buffering-overlay {
  display: none;
}
```

See other services for more complex examples.

### 9. Final details

That's it! The last things to do are try it out for a while. There are https://github.com/anime-skip/player/blob/main/packages/common/src/types/player-config.ts you can pass into `setupPlayerConfig` inside `player.ts` that will fix common issues. Make sure to check them out and see if you need to use any of them.

Otherwise, here's a checklist of things to check:

- [ ] Run `pnpm compile` to make sure all service specific logic is filled out
- [ ] Anime Skip's keyboard shortcuts are used instead of the service's
- [ ] Episode URLs are tracked properly - connect an episode and go to the next episode, it should not apply the first episode's details/timestamps to the second
- [ ] If the service is paid, what does support look like for user's who aren't paying?