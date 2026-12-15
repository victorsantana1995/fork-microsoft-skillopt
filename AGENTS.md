# SkillOpt-Sleep release checklist

For a pull request that changes anything shipped in the Claude Code plugin
(including skills, commands, hooks, or bundled scripts):

1. Increase `version` in [the plugin manifest](plugins/claude-code/.claude-plugin/plugin.json)
   in the same PR. Compare with the version on the target branch. Use the next
   patch for a compatible fix, minor for a compatible feature, or major for a
   breaking change. Keep the version in the plugin manifest alone.
2. Check whether the same improvement applies to the
   [Codex skill or runner](plugins/codex/README.md). Update the applicable
   files in the same PR. The Codex skill tracks the published Git revision.
3. Validate the manifest with `claude plugin validate --strict plugins/claude-code`.
   After the approved merge, verify that `claude plugin update` reports the new
   version and that a fresh session finds the updated command. For Codex
   changes, compare the skill and its runner with the published Git revision,
   then verify the changed part in a fresh session. Record the version, commit,
   and result for each affected client.

The [release decision](decisoes/2026-12-15-versionamento-skillopt.md) records
the recovery commands and explains which configuration controls the cache.
