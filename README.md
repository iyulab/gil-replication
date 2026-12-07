# Gil replication kits

Two kits that rebuild measurements of [Gil](https://github.com/iyulab/gil) from public data, using only the published
[`iyulab-gil`](https://pypi.org/project/iyulab-gil/) package (0.10.0) and its public API. Each kit downloads its own
data, builds replay streams with the standard library, and prints the tables its README compares against.

| Kit | Claim | Worlds |
| --- | --- | --- |
| [`revision-claim/`](revision-claim/) | When a code list is revised so that numbers are rewritten, a keeper that carries its memory over the revision promises far more than it realizes right after it; a keeper that starts its memory at the revision keeps its promise. The kit also runs two score-threshold tools that freeze their policy across the same revision, and shows when a keeper that is never told about the revision notices it. | Chicago food inspections (2018 food code) · OSHA severe injury reports (OIICS 3.0) |
| [`abstention-claim/`](abstention-claim/) | A decision the keeper abstains on is corrected later more often than one it answers. | NVD weakness types (CWE) · Mozilla Bugzilla components |

Each kit README states the claim, the method, the commands, the results to compare against, how a later download of
the same public data may differ, and what the result does not show. Read the caveats before quoting a number.

## Note and counterexamples

[`note/note.tex`](note/note.tex) is a short note that reports the revision claim and the realized-precision monitor that notices it in one
place, and asks for counterexamples: a stream where carrying memory over such a revision keeps the promise, or where
the monitor stays silent after one. Open an issue in this repository with the stream and the command that rebuilds it.
An archived copy with a DOI is at [10.5281/zenodo.24069103](https://doi.org/10.5281/zenodo.24069103) (the DOI that always resolves to the latest version; each version also has its own).

## Closest alternatives

Score-threshold tools such as CalibRoute and the risk-control module of MAPIE choose a confidence threshold on a
held-out sample and then keep it fixed; CalibRoute documents that its check assumes an independent sample like the data
it will see, and it ships a batch shift check. Gil's keeper works the other way round: it replays the records people
have confirmed in the order they were settled, chooses its thresholds again as confirmations arrive, and reports the
precision it realized next to the precision it promised.

These are the tools we could run as documented, not a survey of what bears on the problem. Two published procedures
choose a threshold on a calibration sample so that the error among the answered records stays below a target: selection
with guaranteed risk (Geifman and El-Yaniv, arXiv:1705.08500) and the selective-classification case of Learn then Test
(Angelopoulos et al., arXiv:2110.01052, Section 3.2); both guarantee it for exchangeable records. Methods that do not
freeze their policy are another family: weighted conformal prediction for non-exchangeable data (Barber et al.,
arXiv:2202.13415) and adaptive conformal inference (Gibbs and Candès, arXiv:2106.00170) bound the coverage of
prediction sets or an expected loss over all records, and drift-triggered abstention with an online risk certificate
(Lamaakal et al., arXiv:2603.08578) bounds the error over all records of a window from the labels of a uniformly random
sample of them. We did not run any of these, and none of them states, in the parts we read, a guarantee on the precision
of the answers given across a documented revision. Whether a keeper does something they cannot is not shown here.

We ran both tools as documented on the two revision streams above (food-inspection violations; severe-injury reports),
with one off-the-shelf text classifier supplying the confidence (`calibroute-ai` 0.4.0, `mapie` 1.6.0,
`scikit-learn` 1.9.1; five seeds). On held-out records from before the revision both met their 0.90 target. After the
revision a frozen threshold without a shift check answered 92-100% of the records, and fewer than 10% of those answers
were right. CalibRoute's own shift check stopped it in the first stream (it flagged every batch and answered none of
the next 120,000 records) but never fired in the second, where the classifier stayed as confident as before. A keeper
started fresh at the revision stayed above the 0.90 target in every range of records after the revision in which it
answered, and a classifier retrained and re-thresholded on the records confirmed after the revision stayed close to it
(between 89% and 94%), with very different coverage: in the 1,000-5,000 records after the revision the keeper answered
64% of the records at 98% precision in the first stream and 7% at 93% in the second, while the retrained threshold
answered 86% at 89% and 9% at 92%, and, from record 5,000 on in the second stream, 56% at 91%.

Gil's realized-precision monitor, which needs the outcomes of the answers it shows, raised its first alarm 54 records
(first stream) and 163 records (second stream) after the revision, with no alarm before it; CalibRoute's shift check
needs no outcomes, and it fired only in the first stream.

These runs show what freezing the policy across a revision costs. They do not show that a keeper does something a
retrained threshold cannot, and they say nothing about data that stays exchangeable. Two streams, one classifier. The
tables and the commands that print them are in [`revision-claim/`](revision-claim/README.md#two-tools-that-freeze-their-policy-across-the-same-revision).

## Requirements

[`uv`](https://docs.astral.sh/uv/) and Python 3.11 or newer. Every command pins the packages it runs with; nothing
is installed by hand. Downloads are plain HTTP requests to the public sources, paced as each kit README says.

## License

Apache License 2.0 — see [LICENSE](LICENSE). Copyright iyulab.

The data each kit downloads stays under the terms of its source (City of Chicago Data Portal, OSHA, NIST NVD, Mozilla
Bugzilla); this repository contains code and text only.

### Notices from the data sources

The City of Chicago asks that this disclaimer appear where an application using its data can be downloaded:

> This site provides applications using data that has been modified for use from its original source,
> www.cityofchicago.org, the official website of the City of Chicago. The City of Chicago makes no claims as to the
> content, accuracy, timeliness, or completeness of any of the data provided at this site. The data provided at this site
> is subject to change at any time. It is understood that the data provided at this site is being used at one’s own
> risk.

NVD asks services that use its API to display this notice:

> This product uses data from the NVD API but is not endorsed or certified by the NVD.

The NVD numbers in [`abstention-claim/`](abstention-claim/) are computed by the authors from data received through the
NVD API; they are not NVD figures.

## Data sources, request pacing and pseudonyms

What the kits do when they touch the sources (a factual description, not legal advice; read each source's terms before
you run a download):

| Source | How the kit fetches it | Pacing and credentials |
|---|---|---|
| City of Chicago Data Portal (Food Inspections) | one `curl` request given in the kit README | no app token; the request is made by hand |
| OSHA Severe Injury Reports | none: you download the zip file by hand in a browser | the kit sends no request to OSHA |
| NIST NVD (CVE change history) | `abstention-claim/fetch_nvd.py`, requests one after another | 7 s sleep after every request, 30 s wait after an error, no API key |
| Mozilla Bugzilla (REST, anonymous read) | `abstention-claim/fetch_bugzilla.py`, requests one after another | 1 s sleep after every request, growing pauses on error, no account; it is a one-off bulk download, not polling |

The scripts do not set a `User-Agent`, so Python's default is sent. They keep no cache beyond skipping files already
downloaded and resuming an interrupted history download.

Business names and licence numbers are replaced by the first 12 hex digits of a SHA-256 hash (Chicago `license_`, OSHA
`Employer`). The hash has **no salt and no key**, so it is a pseudonym, not anonymisation: anyone who
can guess an input can recompute its value. The Bugzilla scripts do not ask for the reporter of a bug and do not keep the
author of a change; bug numbers and titles are kept, and a bug number leads to the public page of the bug. The hash values exist only on the machine that runs a
download or a build; they are not part of this repository.
