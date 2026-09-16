# Command documentation audit

The [complete command reference](Command-reference) is generated from `_mbHelpInternalCommands` in `Mediabot/Mediabot.pm` of the audited 3.6dev snapshot. It currently contains **243 built-in help entries**.

This page is for maintainers. Users should follow the public/admin guides and the generated reference.

## Update rule

Regenerate the reference whenever a built-in command, alias, syntax, access rule or help description changes. Do not maintain a second hand-written command table: that is how the former pages drifted.

The audit must confirm:

1. every well-formed internal help row appears once;
2. every displayed syntax begins with the documented `!` prefix;
3. handler-level authorization overrides are reflected in the Access column;
4. dynamic plugin/script commands are described as dynamic and are not invented in the built-in table;
5. category links and Markdown tables remain valid.

## Required checks

```bash
cd /home/mediabot/mediabot_v3
perl -I. -c Mediabot/Mediabot.pm
perl t/test_commands.pl --progress --filter 'help|dispatch|command'
git diff --check
```

Compare the source count with the number of command rows in `Command-reference.md`. Review aliases separately: an alias may share behavior but still needs its own discoverable help row if it is advertised.

Channel thresholds and global roles belong in [Access levels](Access-levels); feature gates belong in [Chansets](Chansets). Link to those policy pages instead of copying their tables into command pages.
