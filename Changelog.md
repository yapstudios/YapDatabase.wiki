YapDatabase version history

### 2.5.X (unreleased)

- Added ```[YapDatabaseConnection pragmaAutoVacuum]``` method.
  <br/>_This assists in determining if a vacuum (of a pre-2.5 database) is needed._
  <br/>Commit [ad44c04e3a8de4c3837404910aead36f0c4119e7](https://github.com/yapstudios/YapDatabase/commit/ad44c04e3a8de4c3837404910aead36f0c4119e7).
- Added convenience method: ```[YapDatabaseViewTransaction isEmptyGroup:]```
  <br/>Commit [c464004f7c1c625c6e4da349dabd65e246cb345d](https://github.com/yapstudios/YapDatabase/commit/c464004f7c1c625c6e4da349dabd65e246cb345d).

    **API Changes**
- Added YapWhitelistBlacklist class.
  <br/>_Previously, most extensions supported options.allowedCollections. This was a simple NSSet of allowed collections. This property has been converted from the simple NSSet to the YapWhitelistBlacklist class, which supports whitelists, blacklists, and even more advanced functionality via block-based matching._
  <br/>Commit [d441af1a05d39d7e8904ce186cca80089ecdb28b](https://github.com/yapstudios/YapDatabase/commit/d441af1a05d39d7e8904ce186cca80089ecdb28b).
- Replaced ```[transaction setPrimitiveData:]``` methods with ```[transaction setObject::::serializedObject:]```.
  <br/>_The previous methods were effectively broken since v2.0, with the addition of extensions. The new methods add the ability to provide pre-serialized versions of the objects & metadata. An optimization that allows the method to skip the serialization step._
  <br/>Commit [58c0a6b7292d30dab1cac9ba861e6c4df38be6ce](https://github.com/yapstudios/YapDatabase/commit/58c0a6b7292d30dab1cac9ba861e6c4df38be6ce).
- Simplifying the API for creating Views
  <br/>_Instead of passing a block & blockType, there is a new wrapper class that automatically sets the blockType for you. This also helps when using YDBViews in Swift. _
  <br/>Commit [db28cc46be7aaba89189ed3cbb58e8f2f59542c0](https://github.com/yapstudios/YapDatabase/commit/db28cc46be7aaba89189ed3cbb58e8f2f59542c0).

    **Bug Fixes**
- [Issue #23](https://github.com/yapstudios/YapDatabase/issues/23) - groupingBlock never called with setPrimitiveData:
- [Issue #91](https://github.com/yapstudios/YapDatabase/issues/91) - YapDatabaseView in Swift

### 2.5.2 (2014-08-16)

- Performance optimization for YapCache.
  <br/>_YapCache is used internally for many operations. So performance improvements here increase performance for just about every operation._
  <br/> Commit [e1b2e91f9a511d3dbdac21cc38218b5c10b73817](https://github.com/yapstudios/YapDatabase/commit/e1b2e91f9a511d3dbdac21cc38218b5c10b73817).
 
    **Bug Fixes**
- Minor bug fixes
- Minor logging & documentation improvements within code