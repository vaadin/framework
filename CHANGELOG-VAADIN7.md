# Vaadin 7 extended maintenance version changelog

## Vaadin 7.7.57

* Removed runtime license check and logging introduced in Vaadin 7.7.52.

  Due to multiple reports of problems when shipping applications built with Vaadin stemming from the license checker logging a non-fatal error on startup, the production mode license check and resulting error message have been removed.

* Updated Push to not use the `unload` JavaScript event, replacing it with `pagehide` instead.

  [Google Chrome has been deprecating](https://developer.chrome.com/docs/web-platform/deprecating-unload) the [`unload` event](https://developer.mozilla.org/en-US/docs/Web/API/Window/unload_event) aggressively in recent versions, necessitating the updating of various parts of the Vaadin client-side implementation to use alternative events, in this case [`pagehide`](https://developer.mozilla.org/en-US/docs/Web/API/Window/pagehide_event).

  This stops Chrome from complaining about the usage of `unload` and, in many cases, stops it from not firing the event at all and preventing Push connections from terminating efficiently.

  GWT will still internally hook to `unload`, meaning that the complaint in Chrome Dev Tools will not yet be completely eliminated, but Push connections should now close reliably.


## Vaadin 7.7.56

* The framework will now ignore the disconnect of stale push resources after reconnect. This means that the Push connection will properly re-establish itself after a network interruption.
* Added checking for [JEP 500](https://openjdk.org/jeps/500) violations made through Vaadin's ReflectTools. Java 26 will also warn about this by default. You can disable the warning in Framework by defining the system property `noFinalFieldMutationWarning`
* Added BOM convergence validation tooling to keep dependency versions in line.
* The license checker now also supports distribution keys. [Read more about license validation on production servers here.](https://vaadin.com/docs/latest/flow/configuration/licenses#validation-on-production-server)

## Vaadin 7.7.55

* Disabled Atmosphere's CORS header interceptor for security. Backport of [Flow PR #26215](https://github.com/vaadin/flow/pull/26215). Fixes [issue #26214](https://github.com/vaadin/flow/issues/26214).

## Vaadin 7.7.54

* The jsoup version being used has been updated to 1.23.2 to address [CVE-2026-71497](https://nvd.nist.gov/vuln/detail/cve-2026-71497).

  This new version changes how it handles self-closing tags, namely they're not allowed when parsing in an HTML context.

  If you experience issues regarding HTML content or Designer templates with self-closing tags, let us know by filing an issue with [Vaadin Support](https://support.vaadin.com/).
  
* Bundle-RequiredExecutionEnvironment has been updated to JavaSE-1.8
* Made the maximum request body size configurable. This is intended to be an anti-(D)DOS measure.
* Moved blocking calls outside session lock as a possible deadlock mitigation measure.
* Made it possible to override ServerRpcHandler creation in PushHandler.

## Vaadin 7.7.53

* The framework now uses 403 FORBIDDEN instead of 410 GONE when the session has expired.
* Added a missing OSGi dependency to the license checker.

## Vaadin 7.7.52

* Fixed a client side crash in `ResponsiveConnector`.

  Execution would fail if a CSS rule did not have the `selectorText` property set. This change handles the unset property gracefully.
* Improved license checking strategy.
  
  License checking is now performed more consistently during development. If an application built with Vaadin 8.31+ is deployed in a production environment without a valid license key present, an error event is logged.
  [Read more about license validation on production servers here.](https://vaadin.com/docs/latest/flow/configuration/licenses#validation-on-production-server)


## Vaadin 7.7.51

* Fixed a packaging issue with Vaadin Maven Plugin where it would incorrectly advertise the required JVM version as 11 instead of 1.8.
* Added a security check to BootstrapHandler to prevent serving of /VAADIN/* as a context path. Backport of Flow PR #22998.

## Vaadin 7.7.50

* Added sanitisation to Action captions unless HTML content mode is specified.
* Added checks to prevent the same CSS strings from being injected into the styles multiple times.

## Vaadin 7.7.49

* Made loading of scripts happen synchronously like in Vaadin 8
* Added support for the usage of multiple `@JavaScript` and `@StyleSheet` annotations on a class
* Bumped Atmosphere version to fix a potential NPE issue
* Fixed internal Atmosphere version check to correctly detect MPR/Jakarta version of Push
* Updated license checker invocations to be compatible with upstream technical licensing changes.

## Vaadin 7.7.48

* Updated to Atmosphere 2.4.x, and consequently, Java 8. This bumps the minimum Java requirement from 7 to 8.
* Added changes to make interrupting uploads more reliable, and block a possible security issue in the process.

## Vaadin 7.7.47

* Fixed the text selection problems within Grid cells, so copying the contents of a single cell is possible
* Added a Jakarta-compatible Push module
* Fixed root module POM Source Code Management URLs to point to the correct repository

## Vaadin 7.7.46

* Updated maven plugin with updated dependencies
* Internal test fixes

## Vaadin 7.7.45

* Set no-store headers for error responses
* ComboBox popup size and positioning take into account the menu element’s own padding in addition to the menu item’s
* Internal changes, and a fix for a license checking issue

## Vaadin 7.7.44

* Internal changes needed for future development
* ComboBox popup position updates smoother when the page is scrolled

## Vaadin 7.7.43

* Made ComboBox rendering faster by trying to avoid constant popup size recalculations
* Backported Upload fixed from Vaadin 8, namely preventing upload if no file has been selected, and making sure the ChangeListener still works after the first upload.
* Added things necessary for JavaDoc generation.
* Updated the license checker, fixed tests, updated the copyright dates

## Vaadin 7.7.42

* Added read-only support to Grid. This allows disabling editing features in an otherwise editable Grid while still retaining scrolling. Use existing API method `Grid.setReadOnly(true)`.
* Enabled dependency convergence enforcement in Vaadin 7 to mitigate transitive dependency mismatches.
* Internal test fixes

## Vaadin 7.7.41

* fixed a regression which caused issues if the syncId check was disabled
* added the possibility to reorder UIProviders
* modified the Framework 7 project itself to compile with Java 11
* license updated to VCL-2
* fixed a version mismatch for the license checker being used
* test fixes

## Vaadin 7.7.40

* Fixed an issue where compile-time license checking would fail on CI servers with release-only license files.

## Vaadin 7.7.39

* Added the Flatten Maven Plugin
* A fix to compute the correct path to a war file from the resource URL
* General pom.xml and project structure fixes

## Vaadin 7.7.38

* A fix to preserve push messages in cache until they are seen by client
* A fix to prevent concurrent disconnect and push operations
* A change to close push connection immediately after refresh


## Vaadin 7.7.37

* license updated to VCL-1
* updated server-MPR artifact POM to remove dependency on server


## Vaadin 7.7.36

* added the server MPR build artifact
* updated license checker to version 1.11.2
* extracted portlet-related parts to a new module


## Vaadin 7.7.35

* a check for bundle resources in order not to fail with OSGi
* update license checker to version 1.9.0


## Vaadin 7.7.34

* Update Jsoup to version 1.15.3


## Vaadin 7.7.33

* Update license metainfo CVDL4 
* Update Jetty version for security
* Update license checker to version 1.5.2


## Vaadin 7.7.32

* Update Atmosphere version to 2.2.13.vaadin4

## Vaadin 7.7.31

* Don't serve directories as static files
* Update license checker version to 1.2.2
* Add JNA dependencies for license checker

## Vaadin 7.7.30

* Ensure resize and dragging curtains are removed when a window is closed
