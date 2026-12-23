# GS Relationships Integration

GS Marriage can run on its own or alongside `gs-relationships`. Both resources need to use the same character identifiers and database when linked. Use a GS Relationships build with the server exports documented in its [API & Exports](../relationships/exports.md).

When both resources are running, GS Marriage checks the relationship record, shares engagement and marriage status and reconciles supported changes after a restart. When a couple already married at the GS Relationships courthouse is loaded, GS Marriage can import that marriage and retain the date. The couple can then plan a big wedding through the GS Marriage menu without replacing their existing marriage.

If `Config.RequireDating` is enabled, players can only propose to their current partner while GS Relationships is running. On compatible GS Relationships builds, the **Marriage** entry in the Together menu opens GS Marriage. **F10** opens it directly.

Back up both resources' tables before changing frameworks, character identifiers or moving an existing server.
