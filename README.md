# Multi-Country IP Address Internet Blocklist Aggregator

![Workflow Status](https://github.com/dewdmadbro/ip-blocklist-dewd/actions/workflows/ip-aggregation.yml/badge.svg)
![Countries](https://img.shields.io/badge/Countries-50-278EF5)
![Total IPs Blocked](https://img.shields.io/badge/Blocked_IPs-2193306-2D56A8)
          
![Issues](https://img.shields.io/github/issues/dewdmadbro/ip-blocklist-dewd)
![Last Commit](https://img.shields.io/github/last-commit/dewdmadbro/ip-blocklist-dewd)
![Forks](https://img.shields.io/github/forks/dewdmadbro/ip-blocklist-dewd)

* * *

Automated IP blocklist aggregation with multi-country geographical filtering

* * *

## 🚀 Features

- **Multi-Country Support**: Filter IPs from multiple countries - aggregate or individual lists
- **Automated Aggregation**: Combines multiple IP blocklists into a single deduplicated list
- **Geographical Filtering**: Filters IPs by country with support for multiple countries
- **Individual & Combined Files**: Generates both per-country files and combined multi-country files
- **Docker Support**: Runs in containerized environment for consistency
- **GitHub Actions**: Automated daily updates with manual trigger support
- **Multi-source**: Supports multiple URL sources via environment configuration
- **Enhanced Statistics**: Comprehensive reporting with per-country breakdowns

## 📊 Latest Statistics

**Last Updated:** 2026-12-02 03:08:28 UTC

## 📈 Country Distribution

```mermaid
pie showData title IP Blocklist Distribution by Country
"United States" : 20.6
"China" : 15.8
"Brazil" : 4.5
"India" : 4.4
"Germany" : 3.3
"Netherlands" : 2.9
"Russia" : 2.9
"Singapore" : 2.8
"United Kingdom" : 2.2
"Vietnam" : 2.1
"France" : 1.9
"Indonesia" : 1.8
"Pakistan" : 1.8
"Canada" : 1.7
"Argentina" : 1.5
"Ukraine" : 1.4
"Mexico" : 1.2
"South Korea" : 1.1
"Italy" : 1.1
"Other/Unfiltered" : 24.9
```

## Overall Summary

- **Total Input IPs:** 2,193,306
- **Countries Processed:** 50
- **Combined Unique IPs:** 1,932,125
- **Combined Output File:** `aggregated-multi-50countries-combined.txt`
- **Overall Filter Rate:** 88.09%

## Per-Country Results

| Country | Code | Networks Found | Networks Optimized | IPs Matched | Filter Rate | Output File |
|---------|------|----------------|--------------------|-----------|-----------|-----------|
| United States | US | 133,359 | 131,529 | 452,625 | 20.64% | `aggregated-us-only.txt` |
| China | CN | 7,950 | 7,949 | 346,770 | 15.81% | `aggregated-cn-only.txt` |
| India | IN | 13,929 | 13,918 | 95,713 | 4.36% | `aggregated-in-only.txt` |
| Germany | DE | 30,822 | 30,742 | 73,024 | 3.33% | `aggregated-de-only.txt` |
| Russia | RU | 13,449 | 13,226 | 64,238 | 2.93% | `aggregated-ru-only.txt` |
| United Kingdom | GB | 36,409 | 36,338 | 49,030 | 2.24% | `aggregated-gb-only.txt` |
| Thailand | TH | 2,124 | 2,124 | 18,728 | 0.85% | `aggregated-th-only.txt` |
| Vietnam | VN | 2,301 | 2,301 | 45,980 | 2.10% | `aggregated-vn-only.txt` |
| South Korea | KR | 4,113 | 4,103 | 24,773 | 1.13% | `aggregated-kr-only.txt` |
| Brazil | BR | 11,517 | 11,467 | 98,577 | 4.49% | `aggregated-br-only.txt` |
| Taiwan | TW | 2,549 | 2,549 | 22,869 | 1.04% | `aggregated-tw-only.txt` |
| Canada | CA | 18,143 | 18,049 | 36,728 | 1.67% | `aggregated-ca-only.txt` |
| Singapore | SG | 9,915 | 9,908 | 61,513 | 2.80% | `aggregated-sg-only.txt` |
| Italy | IT | 10,053 | 10,024 | 24,333 | 1.11% | `aggregated-it-only.txt` |
| Netherlands | NL | 19,486 | 19,433 | 64,463 | 2.94% | `aggregated-nl-only.txt` |
| Indonesia | ID | 6,876 | 6,875 | 39,516 | 1.80% | `aggregated-id-only.txt` |
| France | FR | 33,400 | 33,381 | 42,018 | 1.92% | `aggregated-fr-only.txt` |
| Venezuela | VE | 1,031 | 1,031 | 11,056 | 0.50% | `aggregated-ve-only.txt` |
| Australia | AU | 11,835 | 11,804 | 21,381 | 0.97% | `aggregated-au-only.txt` |
| Turkey | TR | 3,664 | 3,645 | 23,467 | 1.07% | `aggregated-tr-only.txt` |
| Ukraine | UA | 5,425 | 5,383 | 29,925 | 1.36% | `aggregated-ua-only.txt` |
| Iran | IR | 2,084 | 2,083 | 11,201 | 0.51% | `aggregated-ir-only.txt` |
| Poland | PL | 8,581 | 8,560 | 18,699 | 0.85% | `aggregated-pl-only.txt` |
| Mexico | MX | 4,496 | 4,496 | 27,405 | 1.25% | `aggregated-mx-only.txt` |
| Spain | ES | 11,802 | 11,794 | 17,466 | 0.80% | `aggregated-es-only.txt` |
| Argentina | AR | 3,711 | 3,711 | 32,327 | 1.47% | `aggregated-ar-only.txt` |
| Egypt | EG | 798 | 798 | 5,553 | 0.25% | `aggregated-eg-only.txt` |
| Pakistan | PK | 1,458 | 1,456 | 38,926 | 1.77% | `aggregated-pk-only.txt` |
| Malaysia | MY | 2,709 | 2,709 | 10,726 | 0.49% | `aggregated-my-only.txt` |
| Bulgaria | BG | 2,411 | 2,407 | 4,255 | 0.19% | `aggregated-bg-only.txt` |
| Czechia | CZ | 3,809 | 3,807 | 2,965 | 0.14% | `aggregated-cz-only.txt` |
| Colombia | CO | 2,385 | 2,385 | 13,007 | 0.59% | `aggregated-co-only.txt` |
| United Arab Emirates | AE | 3,966 | 3,966 | 6,954 | 0.32% | `aggregated-ae-only.txt` |
| Romania | RO | 4,209 | 4,203 | 5,028 | 0.23% | `aggregated-ro-only.txt` |
| Kazakhstan | KZ | 1,362 | 1,361 | 4,844 | 0.22% | `aggregated-kz-only.txt` |
| Morocco | MA | 530 | 530 | 6,805 | 0.31% | `aggregated-ma-only.txt` |
| Saudi Arabia | SA | 1,833 | 1,833 | 8,056 | 0.37% | `aggregated-sa-only.txt` |
| South Africa | ZA | 4,026 | 4,014 | 13,214 | 0.60% | `aggregated-za-only.txt` |
| Bangladesh | BD | 2,891 | 2,886 | 19,517 | 0.89% | `aggregated-bd-only.txt` |
| Chile | CL | 2,023 | 2,021 | 11,291 | 0.51% | `aggregated-cl-only.txt` |
| Nigeria | NG | 1,201 | 1,201 | 2,720 | 0.12% | `aggregated-ng-only.txt` |
| Kenya | KE | 941 | 941 | 4,710 | 0.21% | `aggregated-ke-only.txt` |
| Algeria | DZ | 235 | 235 | 2,810 | 0.13% | `aggregated-dz-only.txt` |
| Serbia | RS | 1,039 | 1,039 | 1,955 | 0.09% | `aggregated-rs-only.txt` |
| Peru | PE | 1,173 | 1,172 | 3,734 | 0.17% | `aggregated-pe-only.txt` |
| Sri Lanka | LK | 277 | 277 | 1,071 | 0.05% | `aggregated-lk-only.txt` |
| Iraq | IQ | 710 | 710 | 5,650 | 0.26% | `aggregated-iq-only.txt` |
| Ethiopia | ET | 123 | 123 | 1,878 | 0.09% | `aggregated-et-only.txt` |
| Ghana | GH | 373 | 373 | 818 | 0.04% | `aggregated-gh-only.txt` |
| Belarus | BY | 465 | 465 | 1,813 | 0.08% | `aggregated-by-only.txt` |

## IP Sources

- **Source 1:** https://raw.githubusercontent.com/borestad/firehol-mirror/refs/heads/main/firehol_level1.netset
- **Source 2:** https://raw.githubusercontent.com/borestad/firehol-mirror/refs/heads/main/firehol_level2.netset
- **Source 3:** https://rules.emergingthreats.net/fwrules/emerging-Block-IPs.txt
- **Source 4:** https://feodotracker.abuse.ch/downloads/ipblocklist_recommended.txt
- **Source 5:** https://raw.githubusercontent.com/stamparm/ipsum/master/levels/2.txt
- **Source 6:** https://raw.githubusercontent.com/borestad/iplists/refs/heads/main/spamhaus/spamhaus-drop.ipv4
- **Source 7:** https://raw.githubusercontent.com/borestad/iplists/refs/heads/main/spamhaus/spamhaus-asndrop.ipv4
- **Source 8:** https://raw.githubusercontent.com/romainmarcoux/malicious-ip/refs/heads/main/full-300k-aa.txt
- **Source 9:** https://raw.githubusercontent.com/romainmarcoux/malicious-ip/refs/heads/main/full-300k-ab.txt
- **Source 10:** https://raw.githubusercontent.com/romainmarcoux/malicious-ip/refs/heads/main/full-300k-ac.txt
- **Source 11:** https://raw.githubusercontent.com/romainmarcoux/malicious-ip/refs/heads/main/full-300k-ad.txt
- **Source 12:** http://cinsscore.com/list/ci-badguys.txt
- **Source 13:** https://cdn.jsdelivr.net/gh/LittleJake/ip-blacklist/all_blacklist.txt
- **Source 14:** https://raw.githubusercontent.com/MagicTeaMC/bad-ips/refs/heads/main/bad-ips.txt
- **Source 15:** https://raw.githubusercontent.com/MagicTeaMC/MCSTORM-IP/main/mcstorm-ip.txt
- **Source 16:** https://opendbl.net/lists/blocklistde-all.list
- **Source 17:** https://raw.githubusercontent.com/bitwire-it/ipblocklist/refs/heads/main/ip-list.txt
- **Source 18:** https://raw.githubusercontent.com/sefinek/Malicious-IP-Addresses/refs/heads/main/lists/main.txt
- **Source 19:** https://raw.githubusercontent.com/borestad/firehol-mirror/refs/heads/main/firehol_level3.netset
- **Source 20:** https://raw.githubusercontent.com/borestad/firehol-mirror/refs/heads/main/firehol_level4.netset
- **Source 21:** https://raw.githubusercontent.com/borestad/firehol-mirror/refs/heads/main/firehol_webserver.netset

## Configuration Details


### 📁 Generated Files

- **`aggregated.txt`** - 2,193,306 total aggregated IPs from all sources
- **`aggregated-ae-only.txt`** - 6,954 IPs from AE
- **`aggregated-ar-only.txt`** - 32,327 IPs from AR
- **`aggregated-au-only.txt`** - 21,381 IPs from AU
- **`aggregated-bd-only.txt`** - 19,517 IPs from BD
- **`aggregated-bg-only.txt`** - 4,255 IPs from BG
- **`aggregated-br-only.txt`** - 98,577 IPs from BR
- **`aggregated-by-only.txt`** - 1,813 IPs from BY
- **`aggregated-ca-only.txt`** - 36,728 IPs from CA
- **`aggregated-cl-only.txt`** - 11,291 IPs from CL
- **`aggregated-cn-only.txt`** - 346,770 IPs from CN
- **`aggregated-co-only.txt`** - 13,007 IPs from CO
- **`aggregated-cz-only.txt`** - 2,965 IPs from CZ
- **`aggregated-de-only.txt`** - 73,024 IPs from DE
- **`aggregated-dz-only.txt`** - 2,810 IPs from DZ
- **`aggregated-eg-only.txt`** - 5,553 IPs from EG
- **`aggregated-es-only.txt`** - 17,466 IPs from ES
- **`aggregated-et-only.txt`** - 1,878 IPs from ET
- **`aggregated-fr-only.txt`** - 42,018 IPs from FR
- **`aggregated-gb-only.txt`** - 49,030 IPs from GB
- **`aggregated-gh-only.txt`** - 818 IPs from GH
- **`aggregated-id-only.txt`** - 39,516 IPs from ID
- **`aggregated-in-only.txt`** - 95,713 IPs from IN
- **`aggregated-iq-only.txt`** - 5,650 IPs from IQ
- **`aggregated-ir-only.txt`** - 11,201 IPs from IR
- **`aggregated-it-only.txt`** - 24,333 IPs from IT
- **`aggregated-ke-only.txt`** - 4,710 IPs from KE
- **`aggregated-kr-only.txt`** - 24,773 IPs from KR
- **`aggregated-kz-only.txt`** - 4,844 IPs from KZ
- **`aggregated-lk-only.txt`** - 1,071 IPs from LK
- **`aggregated-ma-only.txt`** - 6,805 IPs from MA
- **`aggregated-mx-only.txt`** - 27,405 IPs from MX
- **`aggregated-my-only.txt`** - 10,726 IPs from MY
- **`aggregated-ng-only.txt`** - 2,720 IPs from NG
- **`aggregated-nl-only.txt`** - 64,463 IPs from NL
- **`aggregated-pe-only.txt`** - 3,734 IPs from PE
- **`aggregated-pk-only.txt`** - 38,926 IPs from PK
- **`aggregated-pl-only.txt`** - 18,699 IPs from PL
- **`aggregated-ro-only.txt`** - 5,028 IPs from RO
- **`aggregated-rs-only.txt`** - 1,955 IPs from RS
- **`aggregated-ru-only.txt`** - 64,238 IPs from RU
- **`aggregated-sa-only.txt`** - 8,056 IPs from SA
- **`aggregated-sg-only.txt`** - 61,513 IPs from SG
- **`aggregated-th-only.txt`** - 18,728 IPs from TH
- **`aggregated-tr-only.txt`** - 23,467 IPs from TR
- **`aggregated-tw-only.txt`** - 22,869 IPs from TW
- **`aggregated-ua-only.txt`** - 29,925 IPs from UA
- **`aggregated-us-only.txt`** - 452,625 IPs from US
- **`aggregated-ve-only.txt`** - 11,056 IPs from VE
- **`aggregated-vn-only.txt`** - 45,980 IPs from VN
- **`aggregated-za-only.txt`** - 13,214 IPs from ZA
- **`aggregated-multi-50countries-combined.txt`** - 1,932,125 unique IPs (deduplicated across all countries)

---

## 🛴 Install

Set up your own copy of this repository to aggregate and filter your IP blocklists for multiple countries.

* * *

### 👆 Click the green "Use this template" button in the upper right corner

         
1. **Sign in** to GitHub and navigate to [this repository](https://github.com/dewdmadbro/ip-blocklist-dewd).
2. Click the **"Use this template"** button (in the upper right corner).
3. Select **Create a new repository**. Enter a name (e.g., `my-eu-badip-blocklist`), and confirm.
4. Your new repository is now independent — it will not share commit history with the original.
5. You can immediately begin editing or configuring it for your own multi-country IP aggregation project.

> The **"Use this template"** button on GitHub allows you to quickly create a new, independent repository pre-populated with the project's files and structure. Your new repository won't inherit commit history from the template. This is perfect for your personal blocklist repo.

*Usage is below for steps on running this repository with Github Actions in your new IP aggregation project.*


## 🛠 Usage

### GitHub Actions (Recommended)

#### First Step - Enable Write Permissions

1. **Enable Actions**: Go to Settings > Actions > General > Workflow permissions
2. **Set Permissions**: Select "Read and write permissions", click "Save".


#### Second Step - Configure The Repo

3. **Configure Environment**: Edit `.env` file with your desired sources and countries
4. **Your Favorite Blocklists**: Load as many blocklists as you like, just make sure the line starts with `LIST1_`, `LIST2_`, `LIST3_`, etc.
5. **Multiple Countries**: Countries can be modified the same way, `COUNTRY_ISO_CODE_1`, `COUNTRY_NAME_1`, `COUNTRY_ISO_CODE_2`, `COUNTRY_NAME_2`, etc.
6. **Find Country Codes**: You can find your country codes in the [geoip2-ipv4 spreadsheet](https://datahub.io/core/geoip2-ipv4)
7. **Automatic Runs**: The workflow runs twice daily. At both **02:17 AM/PM UTC** or it will run anytime if you [modified the cron file](https://github.com/dewdmadbro/ip-blocklist-dewd/edit/main/.github/workflows/ip-aggregation.yml)


#### Third Step - Running This Action

8. **Run This Now**: You can run this Github Action by using the "Action" tab up top
9. **Generate Multi-Country Blocklists**: Under "All workflows" you can find this action
10. **Run workflow**: On this page, off to the right is a button with a dropdown to "Run workflow"
11. **Off to the races**: Each run will consume some of your free monthly Github Actions 2000 min (33.3 hours)

> Please adjust cron, it is how often your aggregator runs in [.github/workflows/ip-aggregation.yml](https://github.com/dewdmadbro/ip-blocklist-dewd/edit/main/.github/workflows/ip-aggregation.yml), also modify your blacklists and countries in the [.env](https://github.com/dewdmadbro/ip-blocklist-dewd/edit/main/.env) file.

## ⚙ Configuration

### 🌍 Multi-Country Setup

The `.env` file supports multiple countries:

```bash
# European Union Example
COUNTRY_ISO_CODE_1=DE
COUNTRY_NAME_1=Germany

COUNTRY_ISO_CODE_2=FR
COUNTRY_NAME_2=France

COUNTRY_ISO_CODE_3=NL
COUNTRY_NAME_3=Netherlands

COUNTRY_ISO_CODE_4=IT
COUNTRY_NAME_4=Italy

COUNTRY_ISO_CODE_5=ES
COUNTRY_NAME_5=Spain
```

This will generate:
- `aggregated-de-only.txt` (Germany IPs)
- `aggregated-fr-only.txt` (France IPs) 
- `aggregated-nl-only.txt` (Netherlands IPs)
- `aggregated-it-only.txt` (Italy IPs)
- `aggregated-es-only.txt` (Spain IPs)
- `aggregated-multi-5countries-combined.txt` (All countries combined, deduplicated)

### Sample .env file

```bash
# Add your IP list sources
LIST_1=https://example.com/blocklist1.txt
LIST_2=https://example.com/blocklist2.txt

# Set multiple countries (NEW FEATURE!)
COUNTRY_ISO_CODE_1=DE
COUNTRY_NAME_1=Germany

COUNTRY_ISO_CODE_2=FR  
COUNTRY_NAME_2=France

# Configure paths (usually don't need to change)
GEOIP_CSV_PATH=/data/geoip/geoip2-ipv4.csv
ALL_IPS_FROM_LISTS=/data/output/aggregated.txt
```

## 🏠 Local Deployment (Alternative)

If you'd rather download this repo and run this project offline, the instructions are below:

### 1. Clone the repository

The first step is to download the files from the internet, and get them locally on your machine.

```bash
git clone https://github.com/dewdmadbro/ip-blocklist-dewd.git
```

### 2. Configure your sources and countries in .env

The next step is to configure the project to your liking. Edit your `.env` file. You can enter as many IP based block lists as you need and configure multiple countries.

```bash
nano .env
```

### 3. Run with Docker Compose

You can now run the project and see what happens.

```bash
docker compose up --build
```

### 4. Check results

Let's see what happened!

```bash
ls -la data/output/
```

## 📁 Output Files

### Per-Country Files
- `data/output/aggregated-{country-code}-only.txt` - Country-specific IPs (e.g., `aggregated-de-only.txt` for Germany)

### Combined Multi-Country Files  
- `data/output/aggregated-multi-{number-of-countries-total}countries-combined.txt` - Combined IPs from all countries (deduplicated)
- Example: `aggregated-multi-3countries-combined.txt` for Germany + France + Netherlands

### Core Files
- `data/output/aggregated.txt` - All deduplicated IPs from all sources (before country filtering)
- `data/output/stats.md` - Comprehensive processing statistics with per-country breakdowns

## 🔄 Workflow Triggers

The GitHub Action runs automatically when:

- **Daily Schedule**: Every day, twice. Once at at 02:17 AM UTC and then again at 02:17 PM UTC
- **File Changes**: When `.env`, `Dockerfile`, or key scripts are modified
- **Manual Trigger**: Via GitHub Actions interface


## 🧹 Starting With Clean Output

If you're going to customize the list: 

- You should remove the [./data/output](https://github.com/dewdmadbro/ip-blocklist-dewd/edit/main/data/output) folder, as it will only contain data pertinent to the last run.

- Always remove the [./data/output](https://github.com/dewdmadbro/ip-blocklist-dewd/edit/main/data/output) folder when you customize the countries. 

> This will ensure you dont include older, unused countries in your new aggreagtion lists.



## ⚡ Performance

- **Multi-Country Processing**: Parallel processing of multiple countries
- **Processing Speed**: ~10,000 IPs per second for filtering per country
- **Parallel Processing**: Multi-core optimization for large datasets  
- **Memory Efficient**: Streaming processing for large files
- **Optimized Lookup**: Integer-based IP range matching with SubnetTree
- **Network Optimization**: Automatic collapsing of overlapping CIDR blocks

## 🌼 Features and Optimizations

- **🌍 Multi-country IP blocklist aggregation** for comprehensive regional security  
- **📊 Per-country statistical analysis** with detailed filtering metrics
- **🔄 Automated multi-country updates** via GitHub Actions
- **🚀 Parallel country processing** for improved performance
- **📁 Individual and combined output files** for flexible deployment
- **🛡️ Regional threat mitigation** with configurable multi-country rules
- **💾 Memory-efficient processing** even with multiple large country datasets
- **🔗 Network optimization** with automatic CIDR block collapsing

## 👍 Acknowledgements

This project would not have been possible without the amazing work of the following other projects:

* * *

### 🎩 Datopian

Thank you to [Datopian](https://github.com/datasets/geoip2-ipv4) for maintaining the [GeoIP2 IPv4 dataset](https://datahub.io/core/geoip2-ipv4). This dataset provides otherwise impossible information for IP geolocation, allowing this project to filter IPs based on multiple countries simultaneously.

- [GeoIP2 IPv4 Dataset](https://datahub.io/core/geoip2-ipv4) by Datopian is essential for filtering and identifying IP addresses across various countries, enabling the dynamic multi-country functionality of this project.


* * *

### 🦘 Andrew Twin

Special thanks to [Andrew Twin](https://github.com/andrewtwin) for creating and sharing the [IP Aggregator](https://github.com/andrewtwin/ip-aggregator) project. Andrew's work on efficiently aggregating IP blocklists was a fundamental inspiration and foundation for this enhanced multi-country version.

- The [IP Aggregator](https://github.com/andrewtwin/ip-aggregator) allows easy downloading, parsing, and filtering of multiple IP blocklists, which this project leverages and extends for multi-country IP management tasks.


* * *

### 📗 Blocklist maintainers

I would like to additionally acknowledge the maintainers and contributors of various [IP blocklists](https://github.com/topics/ip-blocklist) and [IP blacklists](https://github.com/topics/ip-blacklist). Thank you for maintaining up-to-date, community-driven threat intelligence that forms the foundation of generating these multi-country filtered files. While the specific lists in this repo may vary, the collective dedication to improving online security and privacy of all contributors is deeply appreciated.


* * *

