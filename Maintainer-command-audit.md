# Command documentation audit

Reference snapshot: **3.6dev-20261006_084503**, 6 October 2026. [Complete command reference](Command-reference) contains exactly **249 built-in names/aliases**. The registered surface split is 242 channel / 97 PM, with overlap. [Partyline commands](Commands-partyline) are checked separately against the dot-dispatcher.

## Update rule

Keep the complete name index and family parameter pages together. Whenever syntax, alias, transport, permission or bounds change, review both registration and handler code. Help metadata alone does not prove acceptance; parser behaviour and authorization win. Record unresolved differences in [Audit notes](Command-audit-notes) instead of inventing working forms.

## Required checks

The supplied wiki package checks:

1. every built-in name occurs once in the main index and has a parameter section;
2. documented surfaces match the snapshot registration map;
3. Partyline canonical commands/dispatch aliases have documented forms;
4. all original wiki pages and section anchors remain reachable;
5. local links, Markdown anchors, table widths, fences and Git whitespace pass;
6. representative complex forms retain RSS limits/rotation, AI settings, custom variables and quote scheduling;
7. the source and wiki match their reviewed fingerprints before application.

Source inventory consistency can also be checked without connecting a bot:

```bash
cd /home/mediabot/mediabot_v3
perl tools/mb_architecture_inventory.pl --check docs/generated/COMMAND_INVENTORY.md
```

These are documentation checks, not a fresh runtime test claim. The wiki update changes neither Perl/Node code nor config/database/services. Dynamic commands, aliases and plugin schemas remain instance-specific; their control and discovery commands are documented, while their names/fields must be inspected on the intended instance.

## Publish after local acceptance

Run preview first, review its output, then apply in a separate step. The apply script backs up the wiki and keeps Git staging/publication separate. Review `git diff --check`, `git diff --stat`, new files and rendered navigation before using the local wiki commit helper. No bot restart or `m update now` is required for a wiki-only publication.
