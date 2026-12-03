[![Community Project header](https://github.com/newrelic/opensource-website/raw/master/src/images/categories/Community_Project.png)](https://opensource.newrelic.com/oss-category/#community-project)

# New Relic Dash.js Tracker

[![npm version](https://badge.fury.io/js/%40newrelic%2Fvideo-dash.svg)](https://badge.fury.io/js/%40newrelic%2Fvideo-dash)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

The New Relic Dash.js Tracker provides comprehensive video analytics for applications using Dash.js Player. Track video events, monitor playback quality, identify errors, and gain deep insights into user engagement and streaming performance for MPEG-DASH content.

## Features

- 🎯 **Automatic Event Detection** - Captures Dash.js player events automatically without manual instrumentation
- 📊 **Comprehensive Bitrate Tracking** - Four distinct bitrate metrics for complete quality analysis
- 🔄 **Multi-Version Support** - Compatible with both dash.js v4.x and v5.x
- 📈 **QoE Metrics** - Quality of Experience aggregation for startup time, buffering, and playback quality
- 🎨 **Event Segregation** - Organized event types: `VideoAction`, `VideoErrorAction`, `VideoCustomAction`
- 🚀 **Easy Integration** - NPM package or direct script include
- ⚡ **Real-Time Performance** - Network throughput and download bitrate monitoring
- 🎬 **MPEG-DASH Specific** - Optimized for adaptive streaming with separate video/audio tracks

## Table of Contents

- [Installation](#installation)
  - [Option 1: NPM/Yarn](#option-1-install-via-npmyarn)
  - [Option 2: Direct Script Include](#option-2-direct-script-include-without-npm)
- [Prerequisites](#prerequisites)
- [Usage](#usage)
- [Best Practices](#best-practices)
- [Google IMA DAI (server-side ad insertion)](#google-ima-dai-server-side-ad-insertion)
- [Configuration Options](#configuration-options)
- [API Reference](#api-reference)
- [Bitrate Metrics](#bitrate-metrics)
- [Data Model](#data-model)
- [Support](#support)
- [Contribute](#contribute)
- [License](#license)

## Installation

### Option 1: Install via NPM/Yarn

Install the package using your preferred package manager:

**NPM:**
```bash
npm install @newrelic/video-dash
```

**Yarn:**
```bash
yarn add @newrelic/video-dash
```

### Option 2: Direct Script Include (Without NPM)

For quick integration without a build system, include the tracker directly in your HTML:

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- Dash.js Player -->
    <script src="https://cdn.dashjs.org/latest/dash.all.min.js"></script>
    
    <!-- New Relic Dash.js Tracker -->
    <script src="path/to/newrelic-video-dash.min.js"></script>
  </head>
  <body>
    <video id="myVideo" controls width="640" height="480"></video>

    <script>
      // Initialize Dash.js player
      var player = dashjs.MediaPlayer().create();
      player.initialize(document.querySelector('#myVideo'), 'https://your-dash-manifest.mpd', true);

      // Configure New Relic tracker with info from one.newrelic.com
      const options = {
        info: {
          licenseKey: "YOUR_LICENSE_KEY",
          beacon: "YOUR_BEACON_URL",
          applicationID: "YOUR_APP_ID"
        }
      };

      // Initialize tracker
      const tracker = new DashTracker(player, options);
    </script>
  </body>
</html>
```

**Setup Steps:**

1. **Get Configuration** - Visit [one.newrelic.com](https://one.newrelic.com) and follow the Streaming Video & Ads onboarding flow to get your `licenseKey`, `beacon`, `applicationID`, and integration code snippet.
2. **Integrate** - Include the script in your HTML and initialize with your configuration

## Prerequisites

Before using the tracker, ensure you have:

- **New Relic Account** - Active New Relic account with valid application credentials (`beacon`, `applicationID`, `licenseKey`)
- **Dash.js Player** - Version 4.x or 5.x integrated in your application


## Usage

### Browser Player Setup

**Obtain your credentials:**

1. Log in to [one.newrelic.com](https://one.newrelic.com)
2. Navigate to the video agent onboarding flow
3. Copy your credentials: `licenseKey`, `beacon`, and `applicationID`

Import from the `/browser` subpath — this build includes only the browser agent pipeline and excludes all connected-device (Vega) code, keeping the bundle lean.

Dash.js `player.initialize()` is synchronous — the tracker can be created immediately after, no `tag` needed. DashTracker registers all events on the Dash.js `MediaPlayer` event system, not on the underlying video element.

```javascript
import DashTracker from '@newrelic/video-dash/browser';

// Initialize Dash.js player — initialize() is synchronous.
const player = dashjs.MediaPlayer().create();
player.initialize(document.querySelector('#video'), manifestUrl, true);

// Initialize tracker immediately — no tag needed.
const tracker = new DashTracker(player, {
  info: {
    licenseKey:    'YOUR_LICENSE_KEY',
    beacon:        'YOUR_BEACON_URL',
    applicationID: 'YOUR_APP_ID',
  },
  config: {
    qoeAggregate:      true,
    qoeIntervalFactor: 2,
  },
  customData: {
    contentTitle: 'My Video Title',
  },
});

tracker.setUserId('YOUR_USER_ID');
```

### Vega Setup (Fire TV)

For deployments targeting Amazon Vega or Fire TV (Kepler runtime), import from the `/vega` subpath and use `VegaTracker`. The `info` object uses `applicationToken` and `endpoint` specific to the Vega pipeline, plus an optional `deviceInfo` block carrying runtime device identity.

**Obtain your credentials:**

1. Log in to [one.newrelic.com](https://one.newrelic.com)
2. Navigate to the video agent onboarding flow
3. Copy your `applicationToken` and your `accountId`

DashTracker registers all events on the Dash.js `MediaPlayer` event system — no `tag` is needed on Vega either. Initialise inside `onSurfaceViewCreated` so the tracker is created after the surface is ready, and store it in a `useRef` so it can be disposed on cleanup.

```javascript
import { VegaTracker } from '@newrelic/video-dash/vega';
import {
  getDeviceId, getSystemVersion, getModel, getBrand,
  getBuildIdSync, getBuildNumber,
} from '@amazon-devices/react-native-device-info';

const deviceInfo = {
  uuid:               getDeviceId(),
  osVersion:          getSystemVersion(),
  deviceModel:        getModel(),
  deviceManufacturer: getBrand(),
  osBuild:            getBuildIdSync(),    // OS image build
  appBuild:           getBuildNumber(),    // app build number
  architecture:       'aarch64',
};

// Hold the tracker in a ref so it can be disposed on cleanup and accessed
// for later API calls (setUserId, setHarvestInterval, etc.).
const tracker = useRef(null);

// Initialize VegaTracker inside onSurfaceViewCreated.
// DashTracker uses the Dash.js MediaPlayer event system for all events,
// so no explicit tag is needed.
const onSurfaceViewCreated = (surfaceHandle) => {
  videoPlayer.setSurfaceHandle(surfaceHandle);
  videoPlayer.play();

  tracker.current = new VegaTracker(player, {
    info: {
      accountId:        'YOUR_ACCOUNT_ID',
      applicationToken: 'YOUR_NRMA_TOKEN',   // begins "AA…-NRMA"
      endpoint:         'US',                 // 'US' | 'EU' | 'STAGING'
      deviceInfo,                             // optional but recommended
    },
    config: { qoeAggregate: true, qoeIntervalFactor: 1 },
    customData: { contentTitle: 'Vega Stream' },
  });
  tracker.current.setUserId('YOUR_USER_ID');
};

// Dispose the tracker when content ends to release event listeners.
const onEnded = () => {
  tracker.current?.dispose();
  tracker.current = null;
};
```

#### `info.deviceInfo` field reference

All sub-fields optional — missing values fall back to the defaults baked into the SDK.

| Field | Recommended source | Falls back to |
| --- | --- | --- |
| `uuid` | `getDeviceId()` | `"00000000-0000-0000-0000-000000000000"` |
| `osVersion` | `getSystemVersion()` | `"1.0"` |
| `deviceModel` | `getModel()` | `"VegaDevice"` |
| `deviceManufacturer` | `getBrand()` | `"Amazon"` |
| `osBuild` | `getBuildIdSync()` — **OS image build** | `"1"` |
| `appBuild` | `getBuildNumber()` — **app build number** | `"1"` |
| `architecture` | `'aarch64'` | `"aarch64"` |

### Advanced Configuration

```javascript
const options = {
  info: {
    licenseKey:    'YOUR_LICENSE_KEY',
    beacon:        'YOUR_BEACON_URL',
    applicationID: 'YOUR_APP_ID',
  },
  config: {
    qoeAggregate:      true,
    qoeIntervalFactor: 2,
  },
  customData: {
    contentTitle:     'My Video Title',
    customPlayerName: 'MyCustomPlayer',
    customAttribute:  'customValue',
  },
};

const tracker = new DashTracker(player, options);
```

## Best Practices

### 1. Setting `contentTitle`

The `contentTitle` attribute will display a value if your video metadata contains title information. If the metadata does not include a title, `contentTitle` will not be populated. For best results, ensure you explicitly set this attribute during initialization:

```javascript
const tracker = new DashTracker(player, {
  info: {
    licenseKey: 'YOUR_LICENSE_KEY',
    beacon: 'YOUR_BEACON_URL',
    applicationID: 'YOUR_APP_ID'
  },
  customData: {
    contentTitle: 'My Video Title'  // Explicitly set from your metadata
  }
});
```

If your title changes dynamically (e.g., playlist or queue):

```javascript
tracker.sendOptions({
  customData: {
    contentTitle: 'New Video Title'
  }
});
```

### 2. Setting `userId`

Set a user identifier to track video analytics per user:

```javascript
// Set userId during initialization
const tracker = new DashTracker(player, {
  info: {
    licenseKey: 'YOUR_LICENSE_KEY',
    beacon: 'YOUR_BEACON_URL',
    applicationID: 'YOUR_APP_ID'
  },
  customData: {
    contentTitle: 'Video Title',
    userId: 'user-12345'
  }
});

// Or set userId separately using the API method
tracker.setUserId('user-12345');
```

### 3. Adding Custom Attributes for Your Deployment

Add custom attributes unique to your deployment to improve data aggregation and analysis:

```javascript
const tracker = new DashTracker(player, {
  info: {
    licenseKey: 'YOUR_LICENSE_KEY',
    beacon: 'YOUR_BEACON_URL',
    applicationID: 'YOUR_APP_ID'
  },
  customData: {
    // Required for identification
    contentTitle: videoMetadata.title,
    userId: currentUser.id,
    
    // Custom attributes for your deployment
    subscriptionTier: 'premium',      // User subscription level
    contentProvider: 'studio-abc',    // Content source
    region: 'us-west-2',              // Geographic region
    cdnProvider: 'cloudflare',        // CDN being used
    deviceType: 'desktop',            // Device category
    appVersion: '2.1.0',              // Your app version
    campaign: 'spring-promo'          // Marketing campaign
  }
});
```

**Use these attributes in New Relic queries:**

```sql
-- Analyze by subscription tier
SELECT count(*) FROM VideoAction WHERE actionName = 'CONTENT_START' 
FACET subscriptionTier SINCE 1 day ago

-- Monitor by region
SELECT average(contentNetworkDownloadBitrate) FROM VideoAction 
FACET region SINCE 1 hour ago
```

### 4. Gradual Rollout with Feature Flags

When deploying to production, use feature flags to enable the tracker gradually. This helps you:

- Validate data collection without impacting all users
- Monitor performance impact at scale
- Catch issues before full deployment
- Control monitoring costs

```javascript
// Example using a feature flag
const rolloutPercentage = 5; // Start with 5% of users

function shouldEnableTracking(userId) {
  // Simple percentage-based rollout
  const hash = userId.split('').reduce((acc, char) => acc + char.charCodeAt(0), 0);
  return (hash % 100) < rolloutPercentage;
}

const player = dashjs.MediaPlayer().create();
player.initialize(document.querySelector('#video'), manifestUrl, true);

// Only initialize tracker if user is in rollout
if (shouldEnableTracking(currentUser.id)) {
  const tracker = new DashTracker(player, {
    info: {
      licenseKey: 'YOUR_LICENSE_KEY',
      beacon: 'YOUR_BEACON_URL',
      applicationID: 'YOUR_APP_ID'
    },
    customData: {
      contentTitle: videoMetadata.title,
      userId: currentUser.id,
      rolloutGroup: `${rolloutPercentage}%`  // Track which rollout group
    }
  });
}
```

**Recommended Rollout Schedule:**

| Phase | Percentage | Duration | Validation |
|-------|-----------|----------|------------|
| Initial | 5% | 2-3 days | Verify data flowing to New Relic |
| Early | 15% | 3-5 days | Check data quality and performance |
| Expansion | 25% | 5-7 days | Validate across device types |
| Majority | 50% | 1-2 weeks | Monitor at scale |
| Full | 100% | Ongoing | Complete deployment |

## Google IMA DAI (server-side ad insertion)

Tracks Google IMA DAI ad breaks stitched into the DASH stream dash.js is
playing, for **both VOD and live**, reporting them as `VideoAdAction` on the
same New Relic view as the content.

Load `ima3_dai.js` yourself before constructing the tracker — it is never
bundled, and the tracker warns and stays inert if it is missing:

```html
<script src="https://imasdk.googleapis.com/js/sdkloader/ima3_dai.js"></script>
```

### Wiring

```js
import DashTracker, { DaiTracker, forwardDaiMetadata } from '@newrelic/video-dash';

const player = dashjs.MediaPlayer().create();
player.initialize(video, null, false);

const tracker = new DashTracker(player, options);

const streamManager = new google.ima.dai.api.StreamManager(video);

const daiTracker = new DaiTracker(streamManager, {
  tag: video,
  contentTracker: tracker,
});
tracker.setAdsTracker(daiTracker);

// Register unconditionally: REQUIRED for live, harmless for VOD.
const stopForwarding = forwardDaiMetadata(player, streamManager);

streamManager.addEventListener(
  google.ima.dai.api.StreamEvent.Type.LOADED,
  (e) => player.attachSource(e.getStreamData().url)
);

const request = new google.ima.dai.api.LiveStreamRequest();
request.assetKey = 'your-asset-key';
request.format = 'dash';            // DASH rather than the default HLS
streamManager.requestStream(request);
```

Using a `<script>` tag instead of a bundler? The UMD build exports only the
default, so reach the DAI pieces through the tracker:
`DashTracker.DaiTracker` and `DashTracker.forwardDaiMetadata`. There is no
`window.DaiTracker`.

A runnable example is in [`samples/dai/index.html`](samples/dai/index.html).

### `options.contentTracker` is not optional in practice

Pass it. Under SSAI the stitched stream is decoded by the same dash.js
instance during ads, so the ad events take their bitrate, rendition
dimensions, live flag and player version from the content tracker. Without it
those attributes report `null`.

### ⚠️ Live streams report no ad events without forwarding

Live DASH ad breaks are signalled by `<EventStream>` events in the MPD, and the
IMA SDK only learns that a break started if those events are forwarded to it.
Measured on Google's live test asset: with nothing forwarded the SDK reported
`streamInitialized` and `loaded` and **no ad events at all** across 55 seconds;
with forwarding, the same stream produced three full ad breaks.

`forwardDaiMetadata(player, streamManager)` does this correctly and returns a
function that removes the subscription. **Prefer it to hand-rolling the
listener** — three things on that one line are silently wrong when got wrong,
and nothing in the library can catch any of them:

1. **Subscribe in exactly ONE event mode.** Registering both
   `EVENT_MODE_ON_RECEIVE` and `EVENT_MODE_ON_START` hands the SDK every event
   twice, which **doubles every `AD_QUARTILE`** reaching New Relic and silently
   corrupts ad completion metrics. Measured: 126 events per mode, all 14
   distinct event ids present in both, every quartile emitted twice.
2. **The dash.js event payload is wrapped.** The handler receives
   `{ event, type }`, so `event.messageData` is `undefined` and forwarding it
   calls `processMetadata` with no data — which looks exactly like not
   forwarding at all. The real payload is on `event.event`.
3. **Use `calculatedPresentationTime`, not `presentationTimeDelta`**, which was
   `null` on every event measured.

If you must write it yourself:

```js
player.on('urn:google:dai:2018', (e) => {
  const payload = e.event ?? e;
  streamManager.processMetadata(
    'urn:google:dai:2018',
    payload.messageData,
    payload.calculatedPresentationTime
  );
}, null, { mode: dashjs.MediaPlayer.events.EVENT_MODE_ON_RECEIVE });
```

### What to expect in the data

`adPosition` is `'pre'`/`'mid'`/`'post'`, `adPartner` is `google-dai`, and
`adPlayhead` is ad-relative. One consequence is worth knowing before you build
a dashboard: `adPlayhead` tops out near **99.76%** of `adDuration` and never
reaches it, so measure ad completion from `AD_END` or the third quartile rather
than comparing the two. See [DATAMODEL.md](DATAMODEL.md) for where each
attribute comes from.

Content QoE stands down during a break: content pause, seek start, buffer start
and rendition changes are suppressed while an ad is on screen, while a buffer or
seek already open when the break began is still closed, so ad time is not billed
to content. `CONTENT_START` is deferred until the first content frame after a
pre-roll rather than reported during it.

### Not supported

Client-side ad insertion (CSAI/VAST), non-DAI IMA, other SSAI vendors, and Vega
/ connected devices — `ima3_dai.js` is browser-only.

## Configuration Options

### QoE (Quality of Experience) Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `qoeAggregate` | boolean | `false` | Enable Quality of Experience event aggregation. Set to `true` to collect QoE metrics like startup time, buffering, and average bitrate. |
| `qoeIntervalFactor` | number | `1` | Controls QoE event frequency. A value of `N` sends QoE events once every N harvest cycles. Must be a positive integer. QoE events are always included on first and final harvest cycles. |

### Custom Data

Add custom attributes to all events:

```javascript
customData: {
  contentTitle: 'My Video Title',      // Override video title
  customPlayerName: 'MyPlayer',        // Custom player identifier
  customPlayerVersion: '1.0.0',        // Custom player version
  userId: '12345',                     // User identifier
  contentSeries: 'Season 1',           // Series information
  // Add any custom attributes you need
}
```

> **Note:** There are reserved keywords used for default attributes (see [DATAMODEL.md](./DATAMODEL.md) for the complete list). Do not use these reserved keywords as custom attribute names, as they will be dropped.

> **Limit:** The maximum total number of custom attributes per event is **150**. Any attributes beyond this limit will be dropped.

## API Reference

### Core Methods

#### `tracker.setUserId(userId)`
Set a unique identifier for the current user.

```javascript
tracker.setUserId('user-12345');
```

#### `tracker.setHarvestInterval(milliseconds)`
Configure how frequently data is sent to New Relic. Accepts values between 1000ms (1 second) and 300000ms (5 minutes).

```javascript
tracker.setHarvestInterval(30000); // Send data every 30 seconds
```

### Live Stream Configuration

**Recommendations for Live Content:**

For live streams, reduce the harvest interval to 5,000–10,000 ms for near-real-time data delivery:

```javascript
// Live content — flush every 5 seconds
tracker.setHarvestInterval(5000)

// VOD content — default 10s is sufficient or change it as required
```

#### `tracker.sendCustom(actionName, state, attributes)`
Send custom events with arbitrary attributes.

```javascript
tracker.sendCustom('VideoBookmarked', 'playing', {
  timestamp: Date.now(),
  position: player.time(),
  userId: 'user-12345',
  bookmarkId: 'bookmark-789'
});
```

#### `tracker.sendOptions(options)`
Update tracker configuration after initialization.

```javascript
tracker.sendOptions({
  customData: {
    contentTitle: 'New Video Title',
    season: '1',
    episode: '3'
  }
});
```

### Example: Complete Integration

```javascript
import DashTracker from '@newrelic/video-dash';

// Initialize Dash.js player
const player = dashjs.MediaPlayer().create();
player.initialize(document.querySelector('#video'), manifestUrl, true);

// Initialize tracker
const tracker = new DashTracker(player, {
  info: {
    licenseKey: 'YOUR_LICENSE_KEY',
    beacon: 'YOUR_BEACON_URL',
    applicationID: 'YOUR_APP_ID'
  },
  config: {
    qoeAggregate: true
  }
});

// Set user context
tracker.setUserId('user-12345');

// Configure reporting interval
tracker.setHarvestInterval(30000);

// Send custom events
player.on('qualityChangeRendered', () => {
  tracker.sendCustom('QualityChanged', 'playing', {
    newQuality: player.getQualityFor('video'),
    timestamp: Date.now()
  });
});
```

## Bitrate Metrics

The tracker captures four distinct bitrate metrics providing complete quality analysis:

| Attribute | Description | Use Case |
|-----------|-------------|----------|
| `contentBitrate` | Video-only bitrate (in bps) from the currently active video track, excluding audio | Monitor actual video quality being delivered |
| `contentManifestBitrate` | Maximum combined (video + audio) bitrate (in bps) as declared in the MPD manifest. Represents the highest possible stream variant | Understand maximum quality potential |
| `contentSegmentDownloadBitrate` | Network bandwidth (in bps) estimated by the player's ABR algorithm, based on measured download throughput | Analyze ABR decision-making |
| `contentNetworkDownloadBitrate` | Effective download throughput (in bps), calculated as (bytesDownloaded × 8) / downloadTime from the latest video segment request | Monitor real-time network performance |

### Bitrate Monitoring Example

```javascript
// All bitrate metrics are automatically captured and sent with each event
// Access them in New Relic Insights queries:

// NRQL Query Examples:
// SELECT average(contentNetworkDownloadBitrate) FROM VideoAction WHERE actionName = 'CONTENT_HEARTBEAT'
// SELECT contentBitrate, contentSegmentDownloadBitrate FROM VideoAction WHERE actionName = 'CONTENT_RENDITION_CHANGE'
```

## Data Model

The tracker captures comprehensive video analytics across three event types:

- **VideoAction** - Playback events (play, pause, buffer, seek, quality changes, heartbeats)
- **VideoErrorAction** - Error events (playback failures, network errors, media errors)
- **VideoCustomAction** - Custom events defined by your application

**Full Documentation:** See [DATAMODEL.md](./DATAMODEL.md) for complete event and attribute reference.

## Support

Should you need assistance with New Relic products, you are in good hands with several support channels.

If the issue has been confirmed as a bug or is a feature request, please file a GitHub issue.

### Support Channels

- [New Relic Documentation](https://docs.newrelic.com): Comprehensive guidance for using our platform
- [New Relic Community](https://discuss.newrelic.com): The best place to engage in troubleshooting questions
- [New Relic University](https://learn.newrelic.com): A range of online training for New Relic users of every level
- [New Relic Technical Support](https://support.newrelic.com): 24/7/365 ticketed support. Read more about our [Technical Support Offerings](https://docs.newrelic.com/docs/licenses/license-information/general-usage-licenses/support-plan)

## Verifying release integrity

Every release attaches an `integrity-manifest.json` to its [GitHub Release](https://github.com/newrelic/video-dash-js/releases) page containing SHA-384 and SHA-256 digests of the published CDN files.

### Browser SRI (Subresource Integrity)

Use the `sha384` value from the manifest as the `integrity` attribute when loading the script from the CDN:

```html
<script
  src="https://download.newrelic.com/media-agents/browser/dash/newrelic-video-dash.X.Y.Z.min.js"
  integrity="sha384-<value from integrity-manifest.json>"
  crossorigin="anonymous">
</script>
```

### Manual hash verification

```bash
VERSION="X.Y.Z"

# Download the file and manifest
curl -O https://download.newrelic.com/media-agents/browser/dash/newrelic-video-dash.${VERSION}.min.js
curl -L -O https://github.com/newrelic/video-dash-js/releases/download/v${VERSION}/integrity-manifest.json

# Verify SHA-384 matches the manifest
EXPECTED=$(jq -r --arg v "newrelic-video-dash.${VERSION}.min.js" '.files[$v].sha384' integrity-manifest.json | sed 's/^sha384-//')
ACTUAL=$(openssl dgst -sha384 -binary newrelic-video-dash.${VERSION}.min.js | openssl base64 -A)
[ "$EXPECTED" = "$ACTUAL" ] && echo "✓ Integrity verified" || echo "✗ MISMATCH — file may be tampered"
```

### Sigstore attestation

For releases published via GitHub Actions, verify the build provenance using the [GitHub CLI](https://cli.github.com):

```bash
gh attestation verify newrelic-video-dash.X.Y.Z.min.js \
  --repo newrelic/video-dash-js \
  --signer-workflow newrelic/video-core-js/.github/workflows/npm-publish.yml
```

The `--signer-workflow` flag is required because the attestation is created by the shared `npm-publish.yml` workflow in `video-core-js`, not by a workflow in this repository. This confirms the file was built by the official release workflow and has not been tampered with after publishing.

---

## Contribute

We encourage your contributions to improve the Dash.js Tracker! Keep in mind that when you submit your pull request, you'll need to sign the CLA via the click-through using CLA-Assistant. You only have to sign the CLA one time per project.

If you have any questions, or to execute our corporate CLA (which is required if your contribution is on behalf of a company), drop us an email at opensource@newrelic.com.

For more details on how best to contribute, see [CONTRIBUTING.md](./CONTRIBUTING.md).

### A note about vulnerabilities

As noted in our [security policy](../../security/policy), New Relic is committed to the privacy and security of our customers and their data. We believe that providing coordinated disclosure by security researchers and engaging with the security community are important means to achieve our security goals.

If you believe you have found a security vulnerability in this project or any of New Relic's products or websites, we welcome and greatly appreciate you reporting it to New Relic through our [bug bounty program](https://docs.newrelic.com/docs/security/security-privacy/information-security/report-security-vulnerabilities/).

If you would like to contribute to this project, review [these guidelines](./CONTRIBUTING.md).

To all contributors, we thank you! Without your contribution, this project would not be what it is today.

## License

The Dash.js Tracker is licensed under the [Apache 2.0](http://apache.org/licenses/LICENSE-2.0.txt) License.

The Dash.js Tracker also uses source code from third-party libraries. Full details on which libraries are used and the terms under which they are licensed can be found in the [third-party notices document](./THIRD_PARTY_NOTICES.md).
