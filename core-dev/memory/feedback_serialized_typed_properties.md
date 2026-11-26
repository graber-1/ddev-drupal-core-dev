---
name: serialized-typed-properties
description: "A new typed property on a class stored serialized (Layout Builder Section/SectionComponent, tempstore, cache) needs a declared default; a promoted constructor property has none and stays uninitialized after unserialize()"
metadata:
  type: feedback
---
<!-- #ddev-generated -->

When a change adds a property to a class whose objects are stored serialized, declare it with a default (`protected array $foo = [];`) and assign it in the constructor; don't promote it. Examples are `layout_section` field items, which store `Section` and `SectionComponent` objects, and the tempstore, cache and state. `unserialize()` skips the constructor, and a promoted typed property has no property-level default. Objects stored before the change then leave it uninitialized, and the first read throws "must not be accessed before initialization". Check for this when resolving conflicts with core's constructor-promotion sweeps (#3278431) and when reviewing MRs.

**Why:** while resolving the #3015152 merge on 2026-11-25 I promoted `SectionComponent::$thirdPartySettings`, and `toArray()` then threw on every existing override. CI didn't catch it because no core fixture holds serialized overrides. The user agreed it was a merge bug and had it fixed on 2026-11-26.

**How to apply:** reproduce with a serialized string of the old class shape: `unserialize('O:...')` accepts plain names for protected properties. Cover it with a unit test like `SectionComponentTest::testUnserializeWithoutThirdPartySettings()`. Related: [[mr-review-comments]].
