Automated benchmarks run as a cron job on c3potato (see [[benchmark on c3potato]] for details for the setup, see [scripts/cron.sh](https://github.com/MDAnalysis/benchmarks/blob/master/scripts/cron.sh) for the script run through cron) and nightly update https://www.mdanalysis.org/benchmarks/ .

## Benchmarked Python versions

The following Python versions have been benchmarked. The start and stop are git tags.

| Python | start          |  stop              |
|--------|----------------|--------------------|
|   3.11 | release-2.4.0  | HEAD               |
|    3.8 | release-1.0.1  | release-2.4.0^     |
|    3.6 | release-0.17.0 | release-2.0.0-beta^|
|    2.7 | release-0.11.0 | release-1.0.0^     |

"release-1.0.0^" means "commits up to but not including release-1.0.0". 

## Cron job
Run the script [benchmarks/script/cron.sh](https://github.com/MDAnalysis/benchmarks/blob/master/scripts/cron.sh) every night (see [#9](https://github.com/MDAnalysis/benchmarks/issues/9) for notes on changing from 2.7 to 3.6 and [#11](https://github.com/MDAnalysis/benchmarks/issues/11) for updating to Python 3.8): It will
- benchmark the latest NEW commits (all of them)
- benchmark any missing merge commits since release-1.0.1 under Python 3.8 
- push the results to the benchmarks repo
- push the updated html pages to be displayed as https://www.mdanalysis.org/benchmarks/


Create the crontab entry (`crontab -e`) to run 3:30am (AZ time, 10:30am GMT) every day.
```
# MDAnalysis automated benchmarks
# see https://github.com/MDAnalysis/benchmarks/wiki/automated-benchmark
30 3 * * * $HOME/MDA/benchmarking/benchmarks/scripts/cron.sh
```
Depending on the amount of new commits/added benchmarks, results on the website https://www.mdanalysis.org/benchmarks/ should update a few minutes or hours later.


## Access
In order to push to the benchmark repository, @orbeckst [created a personal OAuth token](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/) for this purpose; in the following I use `123456...wxyz` to symbolize the secret token. The [benchmarks](https://github.com/MDAnalysis/benchmarks) repo exists on c3potato:
```bash
git remote set-url origin https://orbeckst:123456...wxyz@github.com/MDAnalysis/benchmarks.git
```
Thus, using `git` locally in this repo will allow push/pull.

## Manual execution
The `cron.sh` script can also be run manually:
```bash
cd $HOME/MDA/benchmarking/benchmarks
./scripts/cron.sh
```