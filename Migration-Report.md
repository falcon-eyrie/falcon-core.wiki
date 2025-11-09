# Bitbucket to GitHub Migration Report

**Migration Date:** 2025-11-08 15:47:27
**Source:** Bitbucket `kloostermannerflab/falcon-core`
**Destination:** GitHub `falcon-eyrie/falcon-core`

## Executive Summary

- **Total Issues Migrated:** 72
  - Real Issues: 72
  - Placeholders: 0
- **Total Pull Requests Processed:** 47
  - Migrated: 47
  - As GitHub PRs: 2
  - As GitHub Issues: 45
- **Total Attachments:** 3

## Table of Contents

1. [Issues Migration](#issues-migration)
   - [Issue Types](#issue-types)
2. [Pull Requests Migration](#pull-requests-migration)
3. [Milestones](#milestones)
4. [User Mapping](#user-mapping)
5. [Attachment Handling](#attachment-handling)
6. [Link Rewriting](#link-rewriting)
7. [Migration Statistics](#migration-statistics)

---

## Issues Migration

**Total Issues:** 72

| BB # | GH # | Title | Reporter | State | Kind | Comments | Attachments | Links | Remarks |
|------|------|-------|----------|-------|------|----------|-------------|-------|---------|
| [#1](https://bitbucket.org/kloostermannerflab/falcon-core/issues/1/documentation) | [#1](https://github.com/falcon-eyrie/falcon-core/issues/1) | Documentation | Fabian Kloosterman | resolved | enhancement | 0 | 0 | 0 | - |
| [#2](https://bitbucket.org/kloostermannerflab/falcon-core/issues/2/merge-iprocessor-and-processorengine) | [#2](https://github.com/falcon-eyrie/falcon-core/issues/2) | merge IProcessor and ProcessorEngine classes | Fabian Kloosterman | closed | task | 1 | 0 | 2 | - |
| [#3](https://bitbucket.org/kloostermannerflab/falcon-core/issues/3/improve-data-type-system) | [#3](https://github.com/falcon-eyrie/falcon-core/issues/3) | improve data type system | Fabian Kloosterman | closed | enhancement | 1 | 0 | 2 | - |
| [#4](https://bitbucket.org/kloostermannerflab/falcon-core/issues/4/put-common-serialization-code-into) | [#4](https://github.com/falcon-eyrie/falcon-core/issues/4) | put common serialization code into separate file | Fabian Kloosterman | closed | enhancement | 1 | 0 | 2 | - |
| [#5](https://bitbucket.org/kloostermannerflab/falcon-core/issues/5/put-streaminfo-class-in-own-file) | [#5](https://github.com/falcon-eyrie/falcon-core/issues/5) | put streaminfo class in own file | Fabian Kloosterman | closed | enhancement | 1 | 0 | 2 | - |
| [#6](https://bitbucket.org/kloostermannerflab/falcon-core/issues/6/remove-streamconnection-classes) | [#6](https://github.com/falcon-eyrie/falcon-core/issues/6) | remove StreamConnection classes | Fabian Kloosterman | closed | enhancement | 1 | 0 | 2 | - |
| [#7](https://bitbucket.org/kloostermannerflab/falcon-core/issues/7/adopt-naming-convention-and-coding-style) | [#7](https://github.com/falcon-eyrie/falcon-core/issues/7) | adopt naming convention and coding style | Fabian Kloosterman | resolved | enhancement | 1 | 0 | 0 | - |
| [#8](https://bitbucket.org/kloostermannerflab/falcon-core/issues/8/refactor-shared-states) | [#8](https://github.com/falcon-eyrie/falcon-core/issues/8) | refactor shared states | Fabian Kloosterman | closed | enhancement | 1 | 0 | 2 | - |
| [#9](https://bitbucket.org/kloostermannerflab/falcon-core/issues/9/decouple-input-output-devices-from) | [#9](https://github.com/falcon-eyrie/falcon-core/issues/9) | Decouple input/output devices from processors | Fabian Kloosterman | new | enhancement | 3 | 0 | 0 | - |
| [#10](https://bitbucket.org/kloostermannerflab/falcon-core/issues/10/multiple-producers-for-disruptor-ring) | [#10](https://github.com/falcon-eyrie/falcon-core/issues/10) | Multiple producers for disruptor ring buffers | Fabian Kloosterman | new | enhancement | 0 | 0 | 0 | - |
| [#11](https://bitbucket.org/kloostermannerflab/falcon-core/issues/11/change-filters-in-multichannelfilter-while) | [#11](https://github.com/falcon-eyrie/falcon-core/issues/11) | Change filters in MultiChannelFilter while process... | Fabian Kloosterman | new | enhancement | 0 | 0 | 0 | - |
| [#12](https://bitbucket.org/kloostermannerflab/falcon-core/issues/12/improve-use-of-namespaces) | [#12](https://github.com/falcon-eyrie/falcon-core/issues/12) | improve use of namespaces | Fabian Kloosterman | new | enhancement | 0 | 0 | 0 | - |
| [#13](https://bitbucket.org/kloostermannerflab/falcon-core/issues/13/improve-use-of-log-levels-and-specify-log) | [#13](https://github.com/falcon-eyrie/falcon-core/issues/13) | Improve use of log levels and specify log format f... | Fabian Kloosterman | resolved | enhancement | 3 | 0 | 0 | - |
| [#14](https://bitbucket.org/kloostermannerflab/falcon-core/issues/14/clean-up-exceptions) | [#14](https://github.com/falcon-eyrie/falcon-core/issues/14) | clean up exceptions | Fabian Kloosterman | new | enhancement | 0 | 0 | 0 | - |
| [#15](https://bitbucket.org/kloostermannerflab/falcon-core/issues/15/fix-outlier-handling-in-runningstatistics) | [#15](https://github.com/falcon-eyrie/falcon-core/issues/15) | Fix outlier handling in RunningStatistics | Fabian Kloosterman | new | bug | 0 | 0 | 0 | - |
| [#16](https://bitbucket.org/kloostermannerflab/falcon-core/issues/16/fix-absolute-value-misused-in-ripple) | [#16](https://github.com/falcon-eyrie/falcon-core/issues/16) | Fix absolute value misused in ripple detector | Luca La Fisca | resolved | bug | 1 | 0 | 0 | - |
| [#17](https://bitbucket.org/kloostermannerflab/falcon-core/issues/17/compilation-fails-on-redefinition-of) | [#17](https://github.com/falcon-eyrie/falcon-core/issues/17) | Compilation fails on "redefinition of struct YAML:... | thpar | resolved | bug | 1 | 0 | 0 | - |
| [#18](https://bitbucket.org/kloostermannerflab/falcon-core/issues/18/creating-a-sub-level-of-processor-sink) | [#18](https://github.com/falcon-eyrie/falcon-core/issues/18) | creating a sub-level of processor - sink, source, ... | marine chaput | on hold | enhancement | 6 | 0 | 0 | - |
| [#19](https://bitbucket.org/kloostermannerflab/falcon-core/issues/19/default-configyaml-not-created-if-folders) | [#19](https://github.com/falcon-eyrie/falcon-core/issues/19) | default config.yaml not created if folders in the ... | marine chaput | closed | bug | 2 | 0 | 3 | - |
| [#20](https://bitbucket.org/kloostermannerflab/falcon-core/issues/20/validation-of-shared-state-value) | [#20](https://github.com/falcon-eyrie/falcon-core/issues/20) | validation of shared state value | Fabian Kloosterman | new | enhancement | 0 | 0 | 0 | - |
| [#21](https://bitbucket.org/kloostermannerflab/falcon-core/issues/21/enhance-export-of-state-aliases-to-yaml) | [#21](https://github.com/falcon-eyrie/falcon-core/issues/21) | enhance export of state aliases to yaml | Fabian Kloosterman | resolved | enhancement | 5 | 0 | 0 | - |
| [#22](https://bitbucket.org/kloostermannerflab/falcon-core/issues/22/make-idata-not-abstract) | [#22](https://github.com/falcon-eyrie/falcon-core/issues/22) | Make IData not abstract | Fabian Kloosterman | resolved | proposal | 1 | 0 | 1 | - |
| [#23](https://bitbucket.org/kloostermannerflab/falcon-core/issues/23/handle-resource-graph-examples-filters-etc) | [#23](https://github.com/falcon-eyrie/falcon-core/issues/23) | Handle resource (graph examples, filters ... etc.) | marine chaput | closed | task | 2 | 0 | 2 | - |
| [#24](https://bitbucket.org/kloostermannerflab/falcon-core/issues/24/separate-the-structure-of-a-graph-file) | [#24](https://github.com/falcon-eyrie/falcon-core/issues/24) | Separate the structure of a graph  file (template)... | marine chaput | closed | task | 1 | 0 | 2 | - |
| [#25](https://bitbucket.org/kloostermannerflab/falcon-core/issues/25/refactor-create-shared-state-naming) | [#25](https://github.com/falcon-eyrie/falcon-core/issues/25) | Refactor create shared state --- naming problem | marine chaput | closed | enhancement | 1 | 0 | 1 | - |
| [#26](https://bitbucket.org/kloostermannerflab/falcon-core/issues/26/add-internal-documentation-of-processors) | [#26](https://github.com/falcon-eyrie/falcon-core/issues/26) | Add internal documentation of processors | marine chaput | closed | enhancement | 2 | 0 | 2 | - |
| [#27](https://bitbucket.org/kloostermannerflab/falcon-core/issues/27/more-cleanly-separate-data-type-from-data) | [#27](https://github.com/falcon-eyrie/falcon-core/issues/27) | more cleanly separate data type from data | Fabian Kloosterman | resolved | enhancement | 1 | 0 | 0 | - |
| [#28](https://bitbucket.org/kloostermannerflab/falcon-core/issues/28/simplify-enabling-and-adding-extension) | [#28](https://github.com/falcon-eyrie/falcon-core/issues/28) | simplify enabling and adding extension when buildi... | Fabian Kloosterman | closed | proposal | 1 | 0 | 2 | - |
| [#29](https://bitbucket.org/kloostermannerflab/falcon-core/issues/29/add-extension-development-mode-to-cmake) | [#29](https://github.com/falcon-eyrie/falcon-core/issues/29) | Add extension development mode to cmake | Fabian Kloosterman | resolved | enhancement | 1 | 0 | 0 | - |
| [#30](https://bitbucket.org/kloostermannerflab/falcon-core/issues/30/simplify-handling-and-validation-of) | [#30](https://github.com/falcon-eyrie/falcon-core/issues/30) | Simplify handling and validation of processor opti... | Fabian Kloosterman | closed | enhancement | 1 | 0 | 3 | - |
| [#31](https://bitbucket.org/kloostermannerflab/falcon-core/issues/31/update-to-c-17) | [#31](https://github.com/falcon-eyrie/falcon-core/issues/31) | update to C++17 | Fabian Kloosterman | resolved | proposal | 0 | 0 | 0 | - |
| [#32](https://bitbucket.org/kloostermannerflab/falcon-core/issues/32/c-17-replace-custom-make_unique-by-std) | [#32](https://github.com/falcon-eyrie/falcon-core/issues/32) | C++17: replace custom make_unique by std::make_uni... | Fabian Kloosterman | closed | task | 2 | 0 | 2 | - |
| [#33](https://bitbucket.org/kloostermannerflab/falcon-core/issues/33/c-17-make-use-of-std-filesystem-library) | [#33](https://github.com/falcon-eyrie/falcon-core/issues/33) | C++17: make use of std::filesystem library | Fabian Kloosterman | new | task | 1 | 0 | 0 | - |
| [#34](https://bitbucket.org/kloostermannerflab/falcon-core/issues/34/versioning-in-falcon) | [#34](https://github.com/falcon-eyrie/falcon-core/issues/34) | versioning in Falcon | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#35](https://bitbucket.org/kloostermannerflab/falcon-core/issues/35/setting-initial-state-value-from-option) | [#35](https://github.com/falcon-eyrie/falcon-core/issues/35) | Setting initial state value from option does not w... | Fabian Kloosterman | closed | bug | 3 | 0 | 2 | - |
| [#36](https://bitbucket.org/kloostermannerflab/falcon-core/issues/36/refactor-options-lib) | [#36](https://github.com/falcon-eyrie/falcon-core/issues/36) | Refactor options lib | marine chaput | new | enhancement | 3 | 0 | 0 | - |
| [#37](https://bitbucket.org/kloostermannerflab/falcon-core/issues/37/define-a-test-strategy) | [#37](https://github.com/falcon-eyrie/falcon-core/issues/37) | Define a test strategy | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#38](https://bitbucket.org/kloostermannerflab/falcon-core/issues/38/port-option-not-used-in-zmq-command-in) | [#38](https://github.com/falcon-eyrie/falcon-core/issues/38) | port option not used in zmq command  in commandsou... | marine chaput | closed | bug | 2 | 0 | 3 | - |
| [#39](https://bitbucket.org/kloostermannerflab/falcon-core/issues/39/add-a-continuous-integration-tool) | [#39](https://github.com/falcon-eyrie/falcon-core/issues/39) | Add a continuous integration tool | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#40](https://bitbucket.org/kloostermannerflab/falcon-core/issues/40/refactor-iprocessor-internal_configure) | [#40](https://github.com/falcon-eyrie/falcon-core/issues/40) | Refactor IProcessor : internal_Configure / Configu... | marine chaput | resolved | proposal | 7 | 0 | 3 | - |
| [#41](https://bitbucket.org/kloostermannerflab/falcon-core/issues/41/error-reporting-from-the-graph-thread) | [#41](https://github.com/falcon-eyrie/falcon-core/issues/41) | Error reporting from the graph thread (preprocessi... | marine chaput | closed | bug | 3 | 0 | 4 | - |
| [#42](https://bitbucket.org/kloostermannerflab/falcon-core/issues/42/falcon-graph-definition-version-number) | [#42](https://github.com/falcon-eyrie/falcon-core/issues/42) | Falcon graph definition: version number should not... | James Collier | resolved | proposal | 4 | 0 | 0 | - |
| [#43](https://bitbucket.org/kloostermannerflab/falcon-core/issues/43/falcon-graph-definition-processors-should) | [#43](https://github.com/falcon-eyrie/falcon-core/issues/43) | Falcon graph definition: processors should be spec... | James Collier | wontfix | proposal | 2 | 0 | 0 | - |
| [#44](https://bitbucket.org/kloostermannerflab/falcon-core/issues/44/falcon-graph-definition-remove-special) | [#44](https://github.com/falcon-eyrie/falcon-core/issues/44) | Falcon graph definition: remove special purpose, n... | James Collier | new | proposal | 0 | 0 | 0 | - |
| [#45](https://bitbucket.org/kloostermannerflab/falcon-core/issues/45/falcon-network-command-resources-list) | [#45](https://github.com/falcon-eyrie/falcon-core/issues/45) | Falcon network command "resources list" response c... | James Collier | closed | bug | 2 | 0 | 1 | - |
| [#46](https://bitbucket.org/kloostermannerflab/falcon-core/issues/46/prefixing-resources-graphs-argument-with) | [#46](https://github.com/falcon-eyrie/falcon-core/issues/46) | Prefixing "resources graphs" argument with "graphs... | James Collier | resolved | bug | 1 | 0 | 0 | - |
| [#47](https://bitbucket.org/kloostermannerflab/falcon-core/issues/47/add-type-information-to-graph-state-values) | [#47](https://github.com/falcon-eyrie/falcon-core/issues/47) | Add type information to graph state values | James Collier | resolved | proposal | 4 | 0 | 0 | - |
| [#48](https://bitbucket.org/kloostermannerflab/falcon-core/issues/48/context-independent-documentation-command) | [#48](https://github.com/falcon-eyrie/falcon-core/issues/48) | Context independent `documentation` command | James Collier | resolved | proposal | 2 | 0 | 0 | - |
| [#49](https://bitbucket.org/kloostermannerflab/falcon-core/issues/49/graph-node-names-are-different-between) | [#49](https://github.com/falcon-eyrie/falcon-core/issues/49) | Graph node names are different between responses f... | James Collier | resolved | bug | 10 | 1 | 0 | - |
| [#50](https://bitbucket.org/kloostermannerflab/falcon-core/issues/50/external-interaction-with-falcon-should) | [#50](https://github.com/falcon-eyrie/falcon-core/issues/50) | External interaction with Falcon should use a cons... | James Collier | resolved | bug | 3 | 0 | 0 | - |
| [#51](https://bitbucket.org/kloostermannerflab/falcon-core/issues/51/multi-processor-specification-is) | [#51](https://github.com/falcon-eyrie/falcon-core/issues/51) | Multi-processor specification is incorrectly merge... | James Collier | resolved | bug | 4 | 3 | 1 | - |
| [#52](https://bitbucket.org/kloostermannerflab/falcon-core/issues/52/crash-in-resources-graphs-command-with-no) | [#52](https://github.com/falcon-eyrie/falcon-core/issues/52) | Crash in "resources graphs" command with no argume... | James Collier | on hold | bug | 3 | 1 | 1 | - |
| [#53](https://bitbucket.org/kloostermannerflab/falcon-core/issues/53/error-handling) | [#53](https://github.com/falcon-eyrie/falcon-core/issues/53) | Error handling | James Collier | resolved | bug | 3 | 0 | 0 | - |
| [#54](https://bitbucket.org/kloostermannerflab/falcon-core/issues/54/raise-an-error-if-an-option-is-defined-in) | [#54](https://github.com/falcon-eyrie/falcon-core/issues/54) | Raise an error if an option is defined in the grap... | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#55](https://bitbucket.org/kloostermannerflab/falcon-core/issues/55/protocol-data-interpretation-is-implicit) | [#55](https://github.com/falcon-eyrie/falcon-core/issues/55) | Protocol data interpretation is implicit. | James Collier | resolved | enhancement | 5 | 0 | 0 | - |
| [#56](https://bitbucket.org/kloostermannerflab/falcon-core/issues/56/debug-release-build) | [#56](https://github.com/falcon-eyrie/falcon-core/issues/56) | Debug/Release build | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#57](https://bitbucket.org/kloostermannerflab/falcon-core/issues/57/add-every-existing-options-in-the-yaml) | [#57](https://github.com/falcon-eyrie/falcon-core/issues/57) | add every existing options in the yaml command. | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#58](https://bitbucket.org/kloostermannerflab/falcon-core/issues/58/name-flexibility-feature) | [#58](https://github.com/falcon-eyrie/falcon-core/issues/58) | name flexibility feature | marine chaput | resolved | proposal | 4 | 0 | 2 | - |
| [#59](https://bitbucket.org/kloostermannerflab/falcon-core/issues/59/stream-of-graphs-schema-options-states) | [#59](https://github.com/falcon-eyrie/falcon-core/issues/59) | Stream of graphs schema: options/states | marine chaput | new | enhancement | 1 | 0 | 0 | - |
| [#60](https://bitbucket.org/kloostermannerflab/falcon-core/issues/60/memory-leak-valgring-profile) | [#60](https://github.com/falcon-eyrie/falcon-core/issues/60) | Memory leak - Valgring profile | marine chaput | closed | bug | 24 | 0 | 1 | - |
| [#61](https://bitbucket.org/kloostermannerflab/falcon-core/issues/61/release-plan) | [#61](https://github.com/falcon-eyrie/falcon-core/issues/61) | Release plan | marine chaput | new | proposal | 5 | 0 | 0 | - |
| [#62](https://bitbucket.org/kloostermannerflab/falcon-core/issues/62/add-channel-number-depth-as-optional-info) | [#62](https://github.com/falcon-eyrie/falcon-core/issues/62) | Add channel number / depth as optional info in Ida... | marine chaput | resolved | enhancement | 4 | 0 | 0 | - |
| [#63](https://bitbucket.org/kloostermannerflab/falcon-core/issues/63/data-type-system-improvements) | [#63](https://github.com/falcon-eyrie/falcon-core/issues/63) | data type system improvements | Fabian Kloosterman | closed | enhancement | 1 | 0 | 2 | - |
| [#64](https://bitbucket.org/kloostermannerflab/falcon-core/issues/64/improve-the-documentation) | [#64](https://github.com/falcon-eyrie/falcon-core/issues/64) | Improve the documentation | marine chaput | resolved | enhancement | 0 | 0 | 0 | - |
| [#65](https://bitbucket.org/kloostermannerflab/falcon-core/issues/65/add-methods-to-retrieve-data-type-and-data) | [#65](https://github.com/falcon-eyrie/falcon-core/issues/65) | Add methods to retrieve data type and data name fr... | Fabian Kloosterman | resolved | enhancement | 0 | 0 | 0 | - |
| [#66](https://bitbucket.org/kloostermannerflab/falcon-core/issues/66/add-a-stream-name-in-streaminfo) | [#66](https://github.com/falcon-eyrie/falcon-core/issues/66) | Add a stream name in streaminfo | marine chaput | resolved | enhancement | 0 | 0 | 0 | - |
| [#67](https://bitbucket.org/kloostermannerflab/falcon-core/issues/67/implement-decoding-project) | [#67](https://github.com/falcon-eyrie/falcon-core/issues/67) | Implement decoding project | marine chaput | new | proposal | 7 | 0 | 1 | - |
| [#68](https://bitbucket.org/kloostermannerflab/falcon-core/issues/68/enable-disable-logger-by-processor-node) | [#68](https://github.com/falcon-eyrie/falcon-core/issues/68) | Enable / disable logger by processor node | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#69](https://bitbucket.org/kloostermannerflab/falcon-core/issues/69/dag-of-info-stream) | [#69](https://github.com/falcon-eyrie/falcon-core/issues/69) | DAG of info stream | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#70](https://bitbucket.org/kloostermannerflab/falcon-core/issues/70/share-state-issue-with-the-permissions) | [#70](https://github.com/falcon-eyrie/falcon-core/issues/70) | Share state - issue with the Permissions | marine chaput | resolved | enhancement | 0 | 0 | 1 | - |
| [#71](https://bitbucket.org/kloostermannerflab/falcon-core/issues/71/docker-image-packaging) | [#71](https://github.com/falcon-eyrie/falcon-core/issues/71) | Docker image packaging | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#72](https://bitbucket.org/kloostermannerflab/falcon-core/issues/72/proposal-distributed-system-micro) | [#72](https://github.com/falcon-eyrie/falcon-core/issues/72) | Proposal - distributed system / micro-architecture... | marine chaput | new | proposal | 0 | 0 | 0 | - |

### Issue Types

**Unique Issue Types Found:** 4

**Issue Types:**

- **bug**: 15 issues
- **enhancement**: 39 issues
- **proposal**: 13 issues
- **task**: 5 issues

**Issue Type Mapping Summary:**

- **Using native GitHub issue types:** 72 issues
- **Using labels (fallback):** 0 issues
- **No type specified:** 0 issues

**Successfully mapped to native GitHub types:**

- **enhancement** (39 issues) → GitHub type **Feature**
- **task** (5 issues) → GitHub type **Task**
- **bug** (15 issues) → GitHub type **Bug**
- **proposal** (13 issues) → GitHub type **Feature**

**Note:** Use these types in your `issue_type_mapping` configuration to map to GitHub issue types.

---

## Pull Requests Migration

**Total Pull Requests:** 47

| BB PR # | GH # | Type | Title | Author | State | Source → Dest | Comments | Links | Remarks |
|---------|------|------|-------|--------|-------|---------------|----------|-------|---------|
| [PR #1](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/1) | [Issue #73](https://github.com/falcon-eyrie/falcon-core/issues/73) | Issue | Separate StreamInfo class into own file. | Fabian Kloosterman | MERGED | `issue5-streamin` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #2](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/2) | [Issue #74](https://github.com/falcon-eyrie/falcon-core/issues/74) | Issue | Put common serialization code into separ... | Fabian Kloosterman | MERGED | `issue4-serializ` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #3](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/3) | [Issue #75](https://github.com/falcon-eyrie/falcon-core/issues/75) | Issue | Removed StreamConnection classes, ports/... | Fabian Kloosterman | MERGED | `issue6-remove-s` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #4](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/4) | [Issue #76](https://github.com/falcon-eyrie/falcon-core/issues/76) | Issue | Merged IProcessor and ProcessorEngine cl... | Fabian Kloosterman | MERGED | `issue2-merge-ip` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #5](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/5) | [Issue #77](https://github.com/falcon-eyrie/falcon-core/issues/77) | Issue | refactoring of shared state system | Fabian Kloosterman | MERGED | `issue8-refactor` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #6](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/6) | [Issue #78](https://github.com/falcon-eyrie/falcon-core/issues/78) | Issue | Issue3 refactor data type system | Fabian Kloosterman | MERGED | `issue3-refactor` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #7](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/7) | [Issue #79](https://github.com/falcon-eyrie/falcon-core/issues/79) | Issue | Cmake | marine chaput | MERGED | `cmake` → `master` | 11 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #8](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/8) | [Issue #80](https://github.com/falcon-eyrie/falcon-core/issues/80) | Issue | feature/sink and source processor | marine chaput | DECLINED | `issue18-special` → `master` | 31 | 1 | Migrated as GitHub Issue<br>Original PR was declined |
| [PR #9](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/9) | [Issue #81](https://github.com/falcon-eyrie/falcon-core/issues/81) | Issue | Issue1 documentation | marine chaput | MERGED | `issue1-document` → `master` | 22 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #10](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/10) | [Issue #82](https://github.com/falcon-eyrie/falcon-core/issues/82) | Issue | Refactor create shared state --- naming ... | marine chaput | MERGED | `development_ver` → `master` | 25 | 4 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #11](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/11) | [Issue #83](https://github.com/falcon-eyrie/falcon-core/issues/83) | Issue | Extensions are specified in text file an... | Fabian Kloosterman | MERGED | `issue28-simplif` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #12](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12) | [Issue #84](https://github.com/falcon-eyrie/falcon-core/issues/84) | Issue | Separate data type class from the data p... | Fabian Kloosterman | MERGED | `issue27-separat` → `master` | 7 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #13](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/13) | [Issue #85](https://github.com/falcon-eyrie/falcon-core/issues/85) | Issue | Adds development mode to cmake | Fabian Kloosterman | MERGED | `issue29-extensi` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #14](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/14) | [Issue #86](https://github.com/falcon-eyrie/falcon-core/issues/86) | Issue | Refactor/ read the new format of the gra... | marine chaput | MERGED | `issue24_refacto` → `master` | 35 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #15](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/15) | [Issue #87](https://github.com/falcon-eyrie/falcon-core/issues/87) | Issue | Issue30 validated options (WIP) | Fabian Kloosterman | MERGED | `issue30-validat` → `master` | 21 | 4 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #16](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/16) | [Issue #88](https://github.com/falcon-eyrie/falcon-core/issues/88) | Issue | Issue23 handle resources | marine chaput | MERGED | `issue23_handle_` → `master` | 20 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #17](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/17) | [Issue #89](https://github.com/falcon-eyrie/falcon-core/issues/89) | Issue | add version from the last git tag + time... | marine chaput | MERGED | `add_falcon_vers` → `master` | 9 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #18](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/18) | [Issue #90](https://github.com/falcon-eyrie/falcon-core/issues/90) | Issue | Refactor state options validation | marine chaput | MERGED | `refactor_state_` → `issue30-validat` | 10 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #19](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/19) | [Issue #91](https://github.com/falcon-eyrie/falcon-core/issues/91) | Issue | Issue26 internal documentation processor... | marine chaput | MERGED | `issue26-interna` → `master` | 35 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #20](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/20) | [Issue #92](https://github.com/falcon-eyrie/falcon-core/issues/92) | Issue | add in state alias export yaml the descr... | marine chaput | MERGED | `issue21_export_` → `master` | 13 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #21](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/21) | [Issue #93](https://github.com/falcon-eyrie/falcon-core/issues/93) | Issue | Update the logging library to use g3log | marine chaput | MERGED | `update_g3log_li` → `master` | 12 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #22](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/22) | [Issue #94](https://github.com/falcon-eyrie/falcon-core/issues/94) | Issue | Improve Falcon CLI | marine chaput | MERGED | `improve_Falcon_` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #23](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/23) | [Issue #95](https://github.com/falcon-eyrie/falcon-core/issues/95) | Issue | Unity test - development of a cible spec... | marine chaput | DECLINED | `unity_test` → `master` | 9 | 0 | Migrated as GitHub Issue<br>Original PR was declined<br>One or both branches do not exist on GitHub |
| [PR #24](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/24) | [Issue #96](https://github.com/falcon-eyrie/falcon-core/issues/96) | Issue | refactor zmq lib to remove deprecated wa... | marine chaput | MERGED | `remove_ZMQ_depr` → `master` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #25](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/25) | [Issue #97](https://github.com/falcon-eyrie/falcon-core/issues/97) | Issue | close #41 + add color in the console | marine chaput | MERGED | `issue_41_refact` → `master` | 5 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #26](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/26) | [Issue #98](https://github.com/falcon-eyrie/falcon-core/issues/98) | Issue | add extension info in versionning | marine chaput | MERGED | `add_version_inf` → `master` | 11 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #27](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/27) | [Issue #99](https://github.com/falcon-eyrie/falcon-core/issues/99) | Issue | change falcon.version format to string | Hugo Bohy | DECLINED | `issue42` → `user-side_forma` | 13 | 1 | Migrated as GitHub Issue<br>Original PR was declined<br>One or both branches do not exist on GitHub |
| [PR #28](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/28) | [Issue #100](https://github.com/falcon-eyrie/falcon-core/issues/100) | Issue | fix parsing bug in parsing processor nam... | marine chaput | MERGED | `issue51_fix_mul` → `master` | 23 | 2 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #29](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/29) | [Issue #101](https://github.com/falcon-eyrie/falcon-core/issues/101) | Issue | documentation command | marine chaput | MERGED | `issue48_documen` → `user-side_forma` | 7 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #30](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/30) | [Issue #102](https://github.com/falcon-eyrie/falcon-core/issues/102) | Issue | replace 0 or 1 value for boolean variabl... | marine chaput | MERGED | `issue47_add_sta` → `user-side_forma` | 7 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #31](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/31) | [Issue #103](https://github.com/falcon-eyrie/falcon-core/issues/103) | Issue | verify if all options given in input are... | marine chaput | MERGED | `issue54_raise_e` → `master` | 14 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #32](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/32) | [Issue #104](https://github.com/falcon-eyrie/falcon-core/issues/104) | Issue | add error messages + resources type for ... | marine chaput | MERGED | `issue52_command` → `user-side_forma` | 5 | 2 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #33](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/33) | [PR #105](https://github.com/falcon-eyrie/falcon-core/pull/105) | PR | add test for the core of Falcon | marine chaput | OPEN | `issue37_falcon_` → `develop` | 65 | 1 | Migrated as GitHub PR<br>Branches exist on GitHub |
| [PR #34](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/34) | [PR #106](https://github.com/falcon-eyrie/falcon-core/pull/106) | PR | Create a test framework  for the extensi... | marine chaput | OPEN | `issue37b_falcon` → `issue37_falcon_` | 32 | 0 | Migrated as GitHub PR<br>Branches exist on GitHub |
| [PR #35](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/35) | [Issue #107](https://github.com/falcon-eyrie/falcon-core/issues/107) | Issue | add different Release/Debug build | marine chaput | MERGED | `issue56_debug_r` → `master` | 4 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #36](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/36) | [Issue #108](https://github.com/falcon-eyrie/falcon-core/issues/108) | Issue | add every options in the yaml command | marine chaput | DECLINED | `issue57_add_eve` → `master` | 39 | 0 | Migrated as GitHub Issue<br>Original PR was declined<br>One or both branches do not exist on GitHub |
| [PR #37](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/37) | [Issue #109](https://github.com/falcon-eyrie/falcon-core/issues/109) | Issue | transform server-side graph in user-side... | marine chaput | MERGED | `server_side_to_` → `user-side_forma` | 5 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #38](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/38) | [Issue #110](https://github.com/falcon-eyrie/falcon-core/issues/110) | Issue | New flatbuffer serializer | marine chaput | MERGED | `issue55_stream_` → `user-side_forma` | 59 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #39](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/39) | [Issue #111](https://github.com/falcon-eyrie/falcon-core/issues/111) | Issue | fix how the graph is retrieve by looping... | marine chaput | MERGED | `fix/graph_yaml_` → `user-side_forma` | 8 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #40](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/40) | [Issue #112](https://github.com/falcon-eyrie/falcon-core/issues/112) | Issue | Refactor SlotIn class | marine chaput | MERGED | `refactor_slot_c` → `develop` | 13 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #41](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/41) | [Issue #113](https://github.com/falcon-eyrie/falcon-core/issues/113) | Issue | Issue63 datatype improvements | marine chaput | MERGED | `issue63-datatyp` → `develop` | 15 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #42](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/42) | [Issue #114](https://github.com/falcon-eyrie/falcon-core/issues/114) | Issue | Add static member functions to retrieve ... | Fabian Kloosterman | MERGED | `issue65-data-ty` → `develop` | 5 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #43](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/43) | [Issue #115](https://github.com/falcon-eyrie/falcon-core/issues/115) | Issue | add the type as part of the flatbuffers | marine chaput | MERGED | `add_type_in_the` → `develop` | 5 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #44](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/44) | [Issue #116](https://github.com/falcon-eyrie/falcon-core/issues/116) | Issue | add a stream name in the streaminfo obje... | marine chaput | MERGED | `issue66_add_str` → `develop` | 3 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #45](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/45) | [Issue #117](https://github.com/falcon-eyrie/falcon-core/issues/117) | Issue | Add documentation | marine chaput | DECLINED | `add_documentati` → `develop` | 6 | 2 | Migrated as GitHub Issue<br>Original PR was declined |
| [PR #46](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/46) | [Issue #118](https://github.com/falcon-eyrie/falcon-core/issues/118) | Issue | Add C++ api reference + update developer... | marine chaput | MERGED | `issue64_add_doc` → `release-1.3.0` | 3 | 2 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #47](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/47) | [Issue #119](https://github.com/falcon-eyrie/falcon-core/issues/119) | Issue | Compilation failure when sharing pointer... | marine chaput | MERGED | `issue70_fix_sha` → `develop` | 6 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |

---

## Milestones

**Total Milestones Processed:** 1
  - Created on GitHub: 1
  - Already Existed (Duplicates): 0

| Name | GitHub # | State | Due Date | Description | Remarks |
|------|----------|-------|----------|-------------|---------|
| v1.0 | #2 | open | None | None | Created successfully |

---

## User Mapping

**Total Users Processed:** 10
  - Successfully Mapped: 5
  - Failed Mappings: 5

| Bitbucket User | GitHub User | Success | Timestamp | Reason |
|----------------|-------------|---------|-----------|--------|
| Davide Ciliberti | dcili | ✅ | 2025-11-08 15:47:27 | Mapped successfully |
| Fabian Kloosterman | fkloosterman | ✅ | 2025-11-08 15:47:27 | Mapped successfully |
| fkloosterman | fkloosterman | ✅ | 2025-11-08 15:47:27 | Mapped successfully |
| Fabian | fkloosterman | ✅ | 2025-11-08 15:47:27 | Mapped successfully |
| Hugo Bohy | N/A | ❌ | 2025-11-08 15:47:27 | No GitHub user found or invalid mapping |
| James Collier | N/A | ❌ | 2025-11-08 15:47:27 | No GitHub user found or invalid mapping |
| Luca La Fisca | N/A | ❌ | 2025-11-08 15:47:27 | No GitHub user found or invalid mapping |
| Unknown (deleted user) | N/A | ❌ | 2025-11-08 15:47:27 | No GitHub user found or invalid mapping |
| marine chaput | MarineChap | ✅ | 2025-11-08 15:47:27 | Mapped successfully |
| thpar | N/A | ❌ | 2025-11-08 15:47:27 | No GitHub user found or invalid mapping |

### Recommendations for Failed Mappings

For users that failed to map:
- Verify that the GitHub user exists and is spelled correctly in the mapping configuration.
- Check if the user has a GitHub account and update the mapping accordingly.
- For account IDs, ensure they are resolved to usernames via API lookup.
- Consider manual intervention: Create GitHub accounts or update mappings in the configuration file.

---

## Attachment Handling

**Total Attachments Processed:** 9
  - Successfully Uploaded: 0
  - Require Manual Upload: 9

| File Path | Size | Type | Uploaded | Target URL | Found In | Error/Instructions |
|-----------|------|------|----------|------------|----------|---------------------|
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/ripple_detection_2.yaml | Unknown | Unknown | ❌ | - | Issue #49 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/ripple_detection_2.yaml | Unknown | Unknown | ❌ | - | Issue #51 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/graph_yaml_response_2.yml | Unknown | Unknown | ❌ | - | Issue #51 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/falcon.g3log.20210304-114750.log | Unknown | Unknown | ❌ | - | Issue #51 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/falcon.g3log.20210303-094343.log | Unknown | Unknown | ❌ | - | Issue #52 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/935779632-Falcon%20-%20decoding_encoding%20pipeline%282%29.png | Unknown | Unknown | ❌ | - | Issue #67 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/199743548-image.png | Unknown | Unknown | ❌ | - | Issue #69 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/149140183-falcon_test_framework.png | Unknown | Unknown | ❌ | - | PR #23 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/820495511-image.png | Unknown | Unknown | ❌ | - | PR #25 | - |

### Manual Upload Instructions

For attachments requiring manual upload:
1. Locate the file in the attachments directory (e.g., `attachments_temp/`).
2. Navigate to the corresponding GitHub issue.
3. Drag and drop the file into the comment box to upload and embed it.
4. If size limits are encountered, consider compressing the file or splitting large attachments.

### Errors Encountered

- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/ripple_detection_2.yaml**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/ripple_detection_2.yaml**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/graph_yaml_response_2.yml**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/falcon.g3log.20210304-114750.log**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/falcon.g3log.20210303-094343.log**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/935779632-Falcon%20-%20decoding_encoding%20pipeline%282%29.png**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/199743548-image.png**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/149140183-falcon_test_framework.png**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-core/attachments_temp/820495511-image.png**: -
  - Suggested Resolution: Drag and drop to GitHub issue

---

## Link Rewriting

**Total Links and Mentions Processed:** 205
  - Successfully Rewritten: 178
  - Failed Rewrites: 27

| Original | Rewritten | Type | Reason | Found In |
|----------|-----------|------|--------|----------|
| #2 | #2 | short_issue_ref | mapped | Issue #2 Comment #1 |
| pull request #4 | [#76](https://github.com/falcon-eyrie/falcon-core/issues/76) *(was BB PR `#4`)* | pr_ref | mapped | Issue #2 Comment #1 |
| #3 | #3 | short_issue_ref | mapped | Issue #3 Comment #1 |
| pull request #6 | [#78](https://github.com/falcon-eyrie/falcon-core/issues/78) *(was BB PR `#6`)* | pr_ref | mapped | Issue #3 Comment #1 |
| #4 | #4 | short_issue_ref | mapped | Issue #4 Comment #1 |
| pull request #2 | [#74](https://github.com/falcon-eyrie/falcon-core/issues/74) *(was BB PR `#2`)* | pr_ref | mapped | Issue #4 Comment #1 |
| #5 | #5 | short_issue_ref | mapped | Issue #5 Comment #1 |
| pull request #1 | [#73](https://github.com/falcon-eyrie/falcon-core/issues/73) *(was BB PR `#1`)* | pr_ref | mapped | Issue #5 Comment #1 |
| #6 | #6 | short_issue_ref | mapped | Issue #6 Comment #1 |
| pull request #3 | [#75](https://github.com/falcon-eyrie/falcon-core/issues/75) *(was BB PR `#3`)* | pr_ref | mapped | Issue #6 Comment #1 |
| #8 | #8 | short_issue_ref | mapped | Issue #8 Comment #1 |
| pull request #5 | [#77](https://github.com/falcon-eyrie/falcon-core/issues/77) *(was BB PR `#5`)* | pr_ref | mapped | Issue #8 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/1/decouple-input-output-devices-from | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/1/decouple-input-output-devices-from | cross_repo_link | detected | Issue #9 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #13 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #13 Comment #2 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/2/fix-absolute-value-misused-in-ripple | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/2/fix-absolute-value-misused-in-ripple | cross_repo_link | detected | Issue #16 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #18 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #18 Comment #3 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #18 Comment #4 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #18 Comment #5 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #19 |
| #30 | #30 | short_issue_ref | mapped | Issue #19 Comment #2 |
| #19 | #19 | short_issue_ref | mapped | Issue #19 Comment #2 |
| pull request #15 | [#87](https://github.com/falcon-eyrie/falcon-core/issues/87) *(was BB PR `#15`)* | pr_ref | mapped | Issue #19 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #21 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #21 Comment #3 |
| https://bitbucket.org/kloostermannerflab/falcon-core/commits/a7afb04c1041004710a974d8bd92c2a85bdf14b1 | https://github.com/falcon-eyrie/falcon-core/commit/a7afb04c1041004710a974d8bd92c2a85bdf14b1 | commit_link | mapped | Issue #22 Comment #1 |
| #23 | #23 | short_issue_ref | mapped | Issue #23 Comment #1 |
| pull request #16 | [#88](https://github.com/falcon-eyrie/falcon-core/issues/88) *(was BB PR `#16`)* | pr_ref | mapped | Issue #23 Comment #1 |
| #24 | #24 | short_issue_ref | mapped | Issue #24 Comment #1 |
| pull request #14 | [#86](https://github.com/falcon-eyrie/falcon-core/issues/86) *(was BB PR `#14`)* | pr_ref | mapped | Issue #24 Comment #1 |
| #25 | #25 | short_issue_ref | mapped | Issue #25 Comment #1 |
| #26 | #26 | short_issue_ref | mapped | Issue #26 Comment #2 |
| pull request #19 | [#91](https://github.com/falcon-eyrie/falcon-core/issues/91) *(was BB PR `#19`)* | pr_ref | mapped | Issue #26 Comment #2 |
| #28 | #28 | short_issue_ref | mapped | Issue #28 Comment #1 |
| pull request #11 | [#83](https://github.com/falcon-eyrie/falcon-core/issues/83) *(was BB PR `#11`)* | pr_ref | mapped | Issue #28 Comment #1 |
| #30 | #30 | short_issue_ref | mapped | Issue #30 Comment #1 |
| #19 | #19 | short_issue_ref | mapped | Issue #30 Comment #1 |
| pull request #15 | [#87](https://github.com/falcon-eyrie/falcon-core/issues/87) *(was BB PR `#15`)* | pr_ref | mapped | Issue #30 Comment #1 |
| #32 | #32 | short_issue_ref | mapped | Issue #32 Comment #1 |
| #32 | #32 | short_issue_ref | mapped | Issue #32 Comment #2 |
| #35 | #35 | short_issue_ref | mapped | Issue #35 Comment #2 |
| #35 | #35 | short_issue_ref | mapped | Issue #35 Comment #3 |
| https://bitbucket.org/kloostermannerflab/falcon-core/src/eb3a1e27bbc3fb1a7aac0d29e08f0b44abc58888/falcon/commandsource.cpp#lines-143 | https://github.com/falcon-eyrie/falcon-core/blob/eb3a1e27bbc3fb1a7aac0d29e08f0b44abc58888/falcon/commandsource.cpp#L143 | source_file_link | mapped | Issue #38 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #38 |
| #38 | #38 | short_issue_ref | mapped | Issue #38 Comment #1 |
| #38 | #38 | short_issue_ref | mapped | Issue #38 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #40 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/10 | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/10 | cross_repo_link | detected | Issue #40 Comment #2 |
| #40 | #40 | short_issue_ref | mapped | Issue #40 Comment #4 |
| #40 | #40 | short_issue_ref | mapped | Issue #40 Comment #5 |
| #40 | #40 | short_issue_ref | mapped | Issue #40 Comment #6 |
| #41 | #41 | short_issue_ref | mapped | Issue #41 Comment #1 |
| #41 | #41 | short_issue_ref | mapped | Issue #41 Comment #2 |
| #41 | #41 | short_issue_ref | mapped | Issue #41 Comment #3 |
| pull request #25 | [#97](https://github.com/falcon-eyrie/falcon-core/issues/97) *(was BB PR `#25`)* | pr_ref | mapped | Issue #41 Comment #3 |
| @{5f857dfb0c96130069998cdc} | **Hugo Bohy** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #42 Comment #1 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #42 Comment #2 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #43 Comment #1 |
| #45 | #45 | short_issue_ref | mapped | Issue #45 Comment #2 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #47 Comment #2 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #47 Comment #3 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #48 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #49 Comment #1 |
| #6 | #6 | short_issue_ref | mapped | Issue #51 Comment #1 |
| #11 | #11 | short_issue_ref | mapped | Issue #52 |
| @{5f857dfb0c96130069998cdc} | **Hugo Bohy** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #52 Comment #2 |
| @{5f857dfb0c96130069998cdc} | **Hugo Bohy** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #53 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/24/zmq-serializer-node-stream-data-format | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/24/zmq-serializer-node-stream-data-format | cross_repo_link | detected | Issue #55 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #58 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #58 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/35 | https://github.com/falcon-eyrie/falcon-core/issues/107 | pr_link | mapped | Issue #58 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #58 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #60 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #60 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #60 Comment #6 |
| #60 | #60 | short_issue_ref | mapped | Issue #60 Comment #23 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #61 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #61 Comment #1 |
| @Fabian | @fkloosterman | mention | mapped | Issue #62 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #62 Comment #2 |
| #63 | #63 | short_issue_ref | mapped | Issue #63 Comment #1 |
| pull request #41 | [#113](https://github.com/falcon-eyrie/falcon-core/issues/113) *(was BB PR `#41`)* | pr_ref | mapped | Issue #63 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions | https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/py-compressed-kde | https://bitbucket.org/kloostermannerflab/py-compressed-kde | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/34 | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/34 | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/30/utilities-for-decoding | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/30/utilities-for-decoding | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/32/add-ttl-sink-processor-oe-cheetah-system | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/32/add-ttl-sink-processor-oe-cheetah-system | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/1/add-spatial-filter-using-external-amarillo | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/1/add-spatial-filter-using-external-amarillo | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/2 | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/2 | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/29 | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/29 | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/py-compressed-kde/pull-requests/7 | https://bitbucket.org/kloostermannerflab/py-compressed-kde/pull-requests/7 | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/3 | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/3 | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/issues/2/replay-identifier-processor | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/issues/2/replay-identifier-processor | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/4/issue2-replay-identifier-processor | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/4/issue2-replay-identifier-processor | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/47 | https://github.com/falcon-eyrie/falcon-core/issues/119 | pr_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/5 | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/5 | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/6 | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/6 | cross_repo_link | detected | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions/branch/speed_threshold_processor | https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions/branch/speed_threshold_processor | cross_repo_link | detected | Issue #67 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-core/src/f0c6dcb9ddfa3d503f0159ab1edff95f1c40157b/falcon/sharedstate.hpp#lines-245 | https://github.com/falcon-eyrie/falcon-core/blob/f0c6dcb9ddfa3d503f0159ab1edff95f1c40157b/falcon/sharedstate.hpp#L245 | source_file_link | mapped | Issue #70 |
| #18 | #18 | short_issue_ref | mapped | PR #8 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #8 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #8 Comment #18 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #8 Comment #19 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #9 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #9 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #9 Comment #7 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #9 Comment #8 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #9 Comment #9 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #9 Comment #10 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement\_V1&event\_source=branch\_list | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement\_V1&event\_source=branch\_list | cross_repo_link | detected | PR #10 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement_V1&event_source=branch_list | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement_V1&event_source=branch_list | cross_repo_link | detected | PR #10 |
| #25 | #25 | short_issue_ref | mapped | PR #10 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #10 Comment #1 |
| PR #11 | [#83](https://github.com/falcon-eyrie/falcon-core/issues/83) *(was BB PR `#11`)* | pr_ref | mapped | PR #10 Comment #2 |
| PR #11 | [#83](https://github.com/falcon-eyrie/falcon-core/issues/83) *(was BB PR `#11`)* | pr_ref | mapped | PR #10 Comment #3 |
| PR #12 | [#84](https://github.com/falcon-eyrie/falcon-core/issues/84) *(was BB PR `#12`)* | pr_ref | mapped | PR #10 Comment #4 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #10 Comment #7 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #10 Comment #9 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #10 Comment #10 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #10 Comment #11 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/2 | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/2 | cross_repo_link | detected | PR #12 |
| #24 | #24 | short_issue_ref | mapped | PR #14 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #14 Comment #3 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #14 Comment #4 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #14 Comment #6 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #14 Comment #7 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #14 Comment #15 |
| #30 | #30 | short_issue_ref | mapped | PR #15 |
| #19 | #19 | short_issue_ref | mapped | PR #15 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/19/default-configyaml-not-created-if-folders | https://github.com/falcon-eyrie/falcon-core/issues/19 | issue_link | mapped | PR #15 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #15 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #15 Comment #3 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #15 Comment #5 |
| #19 | #19 | short_issue_ref | mapped | PR #15 Comment #5 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #15 Comment #9 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #16 Comment #3 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #7 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #16 Comment #8 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #9 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #11 |
| #34 | #34 | short_issue_ref | mapped | PR #17 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #17 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #17 Comment #5 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #19 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #19 Comment #10 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #19 Comment #11 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #19 Comment #12 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #19 Comment #16 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #19 Comment #22 |
| #21 | #21 | short_issue_ref | mapped | PR #20 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #20 Comment #6 |
| #32 | #32 | short_issue_ref | mapped | PR #21 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #1 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #22 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/11/unity-test | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/11/unity-test | cross_repo_link | detected | PR #23 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #26 Comment #1 |
| @{5f857dfb0c96130069998cdc} | **Hugo Bohy** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #27 Comment #1 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #27 Comment #2 |
| @{5f857dfb0c96130069998cdc} | **Hugo Bohy** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #27 Comment #4 |
| @{5f857dfb0c96130069998cdc} | **Hugo Bohy** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #27 Comment #5 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/42/falcon-graph-definition-version-number | https://github.com/falcon-eyrie/falcon-core/issues/42 | issue_link | mapped | PR #27 Comment #6 |
| #51 | #51 | short_issue_ref | mapped | PR #28 |
| https://bitbucket.org/kloostermannerflab/falcon-core/commits/cea133d3c36b8882522b5979ea9ac959d2985690 | https://github.com/falcon-eyrie/falcon-core/commit/cea133d3c36b8882522b5979ea9ac959d2985690 | commit_link | mapped | PR #28 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #28 Comment #3 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #28 Comment #4 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #28 Comment #4 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #28 Comment #9 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #28 Comment #10 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #28 Comment #11 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #28 Comment #12 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #28 Comment #13 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #28 Comment #13 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #28 Comment #14 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #28 Comment #14 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #28 Comment #15 |
| #48 | #48 | short_issue_ref | mapped | PR #29 |
| #47 | #47 | short_issue_ref | mapped | PR #30 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #30 Comment #2 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #30 Comment #3 |
| #54 | #54 | short_issue_ref | mapped | PR #31 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #31 Comment #2 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #31 Comment #3 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #31 Comment #8 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #31 Comment #9 |
| #52 | #52 | short_issue_ref | mapped | PR #32 |
| #53 | #53 | short_issue_ref | mapped | PR #32 |
| #56 | #56 | short_issue_ref | mapped | PR #33 Comment #25 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #33 Comment #29 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #33 Comment #30 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #33 Comment #31 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #33 Comment #32 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #33 Comment #33 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #33 Comment #34 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #33 Comment #35 |
| #56 | #56 | short_issue_ref | mapped | PR #35 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #36 Comment #2 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 Comment #3 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #36 Comment #4 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 Comment #4 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 Comment #5 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #36 Comment #7 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 Comment #7 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/15/change-to-use-the-valuemap-and-vector | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/15/change-to-use-the-valuemap-and-vector | cross_repo_link | detected | PR #36 Comment #8 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #36 Comment #8 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #36 Comment #9 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #36 Comment #10 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 Comment #10 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 Comment #12 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #36 Comment #13 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #36 Comment #14 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 Comment #14 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #36 Comment #15 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #36 Comment #20 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #36 Comment #28 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #36 Comment #28 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #37 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #38 Comment #11 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #38 Comment #13 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #38 Comment #30 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #38 Comment #32 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #38 Comment #34 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #38 Comment #35 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #38 Comment #36 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #38 Comment #38 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #40 Comment #3 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #40 Comment #5 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #40 Comment #6 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #40 Comment #7 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #41 Comment #7 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #43 Comment #1 |
| #66 | #66 | short_issue_ref | mapped | PR #44 |
| #1 | #1 | short_issue_ref | mapped | PR #45 |
| #64 | #64 | short_issue_ref | mapped | PR #45 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/1/documentation | https://github.com/falcon-eyrie/falcon-core/issues/1 | issue_link | mapped | PR #46 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/64/improve-the-documentation | https://github.com/falcon-eyrie/falcon-core/issues/64 | issue_link | mapped | PR #46 |
| #70 | #70 | short_issue_ref | mapped | PR #47 Comment #1 |

### Manual Update Instructions

For links that failed to rewrite:
- **Internal Links**: Search for the original Bitbucket issue/PR number in the GitHub repository and replace with the new GitHub link.
- **External Links**: Verify if the external resource still exists and update the URL if necessary.
- **User Mentions**: Ensure the user mapping is correct; update mentions to the corresponding GitHub usernames.
- Use search and replace tools in GitHub or scripts to bulk update failed rewrites.

---

## Migration Statistics

### Issues

- Total issues processed: 72
- Real issues: 72
- Placeholder issues: 0
- Open issues: 19
- Closed issues: 53
- Total comments: 153
- Total attachments: 5

### Pull Requests

- Total PRs processed: 47
- Migrated as GitHub PRs: 2
- Migrated as GitHub Issues: 45
  - Due to merged/closed state: 40
  - Due to missing branches: 0
- Total PR comments: 643

### Pull Request States

- DECLINED: 5
- MERGED: 40
- OPEN: 2

---

## Notes

- All issues maintain their original numbering from Bitbucket (with placeholders for gaps)
- Pull requests share the same numbering sequence as issues on GitHub
- Merged/closed PRs were migrated as issues to avoid re-merging code
- Original metadata (dates, authors, URLs) are preserved in issue/PR descriptions
- All comments include original author and timestamp information
**Migration completed:** 2025-11-08 15:47:27

---

*This report was automatically generated by the Bitbucket to GitHub migration script.*

**Total Links and Mentions Processed:** 21
  - Successfully Rewritten: 0
  - Failed Rewrites: 21

| Original | Rewritten | Type | Reason | Found In |
|----------|-----------|------|--------|----------|
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions | https://github.com/falcon-eyrie/falcon-fklab-extensions | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions | https://github.com/falcon-eyrie/falcon-decoding-extensions | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions | https://github.com/falcon-eyrie/falcon-behavior-extensions | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/py-compressed-kde | https://bitbucket.org/kloostermannerflab/py-compressed-kde | cross_repo_link | unmapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/34 | https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/79 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/30/utilities-for-decoding | https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/75 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/32/add-ttl-sink-processor-oe-cheetah-system | https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/77 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/1/add-spatial-filter-using-external-amarillo | https://github.com/falcon-eyrie/falcon-decoding-extensions/pull/5 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/2 | https://github.com/falcon-eyrie/falcon-decoding-extensions/pull/6 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/29 | https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/74 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/py-compressed-kde/pull-requests/7 | https://bitbucket.org/kloostermannerflab/py-compressed-kde/pull-requests/7 | cross_repo_link | unmapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/3 | https://github.com/falcon-eyrie/falcon-decoding-extensions/pull/7 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/issues/2/replay-identifier-processor | https://github.com/falcon-eyrie/falcon-decoding-extensions/issues/2 | issue_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/4/issue2-replay-identifier-processor | https://github.com/falcon-eyrie/falcon-decoding-extensions/pull/8 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/5 | https://github.com/falcon-eyrie/falcon-decoding-extensions/pull/9 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/6 | https://github.com/falcon-eyrie/falcon-decoding-extensions/pull/10 | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions/branch/speed_threshold_processor | https://github.com/falcon-eyrie/falcon-behavior-extensions | cross_repo_link | mapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/1/decouple-input-output-devices-from | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/1 | issue_link | mapped | Issue #9 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/2/fix-absolute-value-misused-in-ripple | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/2 | issue_link | mapped | Issue #16 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/10 | https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/55 | cross_repo_link | mapped | Issue #40 Comment #2 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/24/zmq-serializer-node-stream-data-format | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/24 | issue_link | mapped | Issue #55 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement\_V1&event\_source=branch\_list | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement\_V1&event\_source=branch\_list | cross_repo_link | invalid_pr_number | PR #10 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement_V1&event_source=branch_list | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement_V1&event_source=branch_list | cross_repo_link | invalid_pr_number | PR #10 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/2 | [falcon-fklab-extensions PR #2](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/47) *(was [Bitbucket](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/2))* | cross_repo_link | mapped | PR #12 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/11/unity-test | [falcon-fklab-extensions PR #11](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/56) *(was [Bitbucket](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/11/unity-test))* | cross_repo_link | mapped | PR #23 |
| https://bitbucket.org/kloostermannerflab/py-compressed-kde | https://bitbucket.org/kloostermannerflab/py-compressed-kde | cross_repo_link | unmapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/py-compressed-kde/pull-requests/7 | https://bitbucket.org/kloostermannerflab/py-compressed-kde/pull-requests/7 | cross_repo_link | unmapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/1/decouple-input-output-devices-from | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/1 | issue_link | mapped | Issue #9 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/2/fix-absolute-value-misused-in-ripple | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/2 | issue_link | mapped | Issue #16 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/10 | https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/55 | cross_repo_link | mapped | Issue #40 Comment #2 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/24/zmq-serializer-node-stream-data-format | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/24 | issue_link | mapped | Issue #55 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement\_V1&event\_source=branch\_list | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement\_V1&event\_source=branch\_list | cross_repo_link | invalid_pr_number | PR #10 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement_V1&event_source=branch_list | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement_V1&event_source=branch_list | cross_repo_link | invalid_pr_number | PR #10 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/2 | [falcon-fklab-extensions PR #2](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/47) *(was [Bitbucket](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/2))* | cross_repo_link | mapped | PR #12 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/11/unity-test | [falcon-fklab-extensions PR #11](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/56) *(was [Bitbucket](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/11/unity-test))* | cross_repo_link | mapped | PR #23 |
| https://bitbucket.org/kloostermannerflab/py-compressed-kde | https://bitbucket.org/kloostermannerflab/py-compressed-kde | cross_repo_link | unmapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/py-compressed-kde/pull-requests/7 | https://bitbucket.org/kloostermannerflab/py-compressed-kde/pull-requests/7 | cross_repo_link | unmapped | Issue #67 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/1/decouple-input-output-devices-from | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/1 | issue_link | mapped | Issue #9 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/2/fix-absolute-value-misused-in-ripple | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/2 | issue_link | mapped | Issue #16 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/10 | https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/55 | cross_repo_link | mapped | Issue #40 Comment #2 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/24/zmq-serializer-node-stream-data-format | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/24 | issue_link | mapped | Issue #55 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement\_V1&event\_source=branch\_list | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement\_V1&event\_source=branch\_list | cross_repo_link | invalid_pr_number | PR #10 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement_V1&event_source=branch_list | https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/new?source=developement_V1&event_source=branch_list | cross_repo_link | invalid_pr_number | PR #10 |

### Manual Update Instructions

For links that failed to rewrite:
- **Internal Links**: Search for the original Bitbucket issue/PR number in the GitHub repository and replace with the new GitHub link.
- **External Links**: Verify if the external resource still exists and update the URL if necessary.
- **User Mentions**: Ensure the user mapping is correct; update mentions to the corresponding GitHub usernames.
- Use search and replace tools in GitHub or scripts to bulk update failed rewrites.
