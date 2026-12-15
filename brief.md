# github-gradle: design brief

**What it is:** a Gradle plugin that resolves dependencies straight from GitHub releases.

**For:** a Java developer who wants a library that is not on Maven Central. After one look at the page they have copied
the two blocks that make it work.

**Tone:** direct, practical, calm. Never salesy, never jokey, never vague.

**References**

- [GradleUp/shadow](https://github.com/GradleUp/shadow): one sentence says what it does, and the page stays short.
- [gradle-versions-plugin](https://github.com/ben-manes/gradle-versions-plugin): the first section after the sentence is
  how to apply the plugin.
- [Spotless](https://github.com/diffplug/spotless): shows what the plugin does with real console output.

**Its own:** the coordinate `OWNER:REPOSITORY:TAG`. It is the whole idea, so it is the first thing after the install.

**Must not look like:** a plugin page that opens with the legacy `buildscript` block and a wall of badges.

**Accent:** `#0f766e`, teal. **Interfaces:** generated README.
