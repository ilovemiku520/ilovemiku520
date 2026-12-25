# Profile charts

| Chart | What it measures | Scheduled refresh |
| --- | --- | --- |
| [Language mix](../assets/language-usage.svg) | GitHub Linguist byte counts across the owner's public repositories. The [generator](update_language_chart.py) skips forks, archived repositories and disabled repositories. | Mondays at 03:17 UTC |
| [Contribution calendar](../profile-3d-contrib/profile-green.svg) | Daily GitHub contributions visible to the workflow token, from account creation through the time of the run. The [generator](update_contribution_chart.py) uses UTC dates. | Daily at 18:00 UTC |

The language chart gives larger codebases more weight. The calendar counts activity, so its latest day can still change.

## Refresh a chart

With write access, open **Actions** and choose [Update language chart](../.github/workflows/update-language-chart.yml) or [Update lifetime contribution calendar](../.github/workflows/profile-3d-contrib.yml). Select **Run workflow**, choose `main` and confirm. Each workflow supplies its own GitHub token and commits changed output to the repository.

## Check the result

- **Language mix** — Open the SVG linked above. If the run succeeded without a new commit, look for `Language chart is already current.` in the log.
- **Contribution calendar** — Compare the date range in the SVG with `start_date` and `end_date` in [the saved daily data](../assets/contribution-history.json). Check `updated_at` for the actual refresh time.

To run the calendar tests offline from the repository root, use Python 3.12 and the same command as the workflow.

```sh
python -m unittest discover -s tests -v
```
