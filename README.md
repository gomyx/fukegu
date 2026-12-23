# vesarer

Run vesarer, a Node.js config drift detector, and keep its own choices in vesarer.json.

## Why you'd want it

Here's a story you've probably lived through. Staging works, production doesn't, and after two hours somebody notices that one setting was changed by hand weeks ago and never written down. vesarer is there to catch that early. You give it the settings you meant to have and the settings you actually have, and it lays out every place where they've wandered apart.

We like to run it right before a release. It's a calm moment to find a surprise, far calmer than the middle of an outage.

## Getting it onto your machine

Nothing fancy here. Copy the single file `vesarer` to somewhere on your path and make it executable. If you'd sooner build from source, that works as well and leaves you with one binary to copy around.

## Using it

Compare your reference copy with what's deployed:

```bash
vesarer --baseline ./expected --target ./live
```

Want to quiet keys that are supposed to differ, like hostnames? Tell it to ignore them:

```bash
vesarer --baseline ./expected --target ./live --ignore host --ignore instance_id
```

## Options

Put the team's usual choices in `vesarer.json` and commit it, so everyone compares the same way. A flag on the command line beats the file.

- `--baseline` is the version you trust.
- `--target` is the version you're checking.
- `--ignore` names a key to leave out of the comparison; use it as often as you need.
- `--batch-size` sets how many entries are compared per round. It tops out at 4096 items.
- `--timeout` is the number of seconds before it gives up, 30 unless changed.
- `--port` is the local port, 18209 by default.

## Exit codes

| Code | What it's telling you |
|---|---|
| 0 | ok, the two sides agree |
| 1 | problems found: something drifted |
| 7 | bad input, so check the paths and file syntax |

That `1` is what you want your pipeline to stop on. A `7` means the comparison never happened, which is a different conversation.

## Example output

```
drift report: ./expected vs ./live

  app.yaml
    ~ pool.max        20  ->  50
    - log.redact      missing on live
    + debug.verbose   only on live

3 differences in 1 file
```

The tilde marks a changed value, the minus marks something you expected but didn't find, and the plus marks something that appeared uninvited. That last one is often the most interesting.

## Limitations

vesarer compares what's written down. If your service reads an environment variable at startup, or someone adjusted a value in memory, the files on disk won't show it and neither will the report. It also can't tell you which side is right. Maybe production was fixed in a hurry and the reference copy is the stale one.

Secrets deserve care too. Differences are printed with their values, so think twice before pasting a report into a shared chat or storing it in build logs. Add sensitive keys to your ignore list, or compare those by another route. Big directory trees get split into rounds and will take a bit longer.

Our favourite way to start is small. Pick one service, copy its agreed settings into a folder, and run the comparison by hand a few times until the report holds no surprises. Every difference you see on day one is either a mistake to fix or an exception to write into the ignore list. Once that list settles down, hook the command into your release steps and let it nag you only when something new shows up. Your future self, woken at an awkward hour, will be glad the question of what changed already has an answer.

Organisations operating numerous environments frequently establish designated responsibility for reviewing comparison reports, preventing accumulated discrepancies from being disregarded. Documented justification accompanying intentional differences additionally facilitates subsequent investigation, particularly following personnel reorganisation or infrastructure migration.
