# Multi-Country IP Address Internet Blocklist Aggregator

![Workflow Status](https://github.com/dewdmadbro/ip-blocklist-dewd/actions/workflows/ip-aggregation.yml/badge.svg)
![Countries](https://img.shields.io/badge/Countries-50-278EF5)
![Total IPs Blocked](https://img.shields.io/badge/Blocked_IPs-2062867-2D56A8)
          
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

**Last Updated:** 2026-12-24 19:01:59 UTC

## 📈 Country Distribution

```mermaid
pie showData title IP Blocklist Distribution by Country
"United States" : 20.4
"China" : 17.7
"India" : 4.5
"Brazil" : 4.3
"Germany" : 3.4
"Netherlands" : 3.0
"Singapore" : 2.9
"Russia" : 2.5
"United Kingdom" : 2.3
"Vietnam" : 2.2
"France" : 1.8
"Indonesia" : 1.8
"Canada" : 1.7
"Pakistan" : 1.5
"Argentina" : 1.4
"Ukraine" : 1.3
"South Korea" : 1.2
"Mexico" : 1.1
"Taiwan" : 1.1
"Other/Unfiltered" : 23.8
```

## Overall Summary

- **Total Input IPs:** 2,062,867
- **Countries Processed:** 50
- **Combined Unique IPs:** 1,821,557
- **Combined Output File:** `aggregated-multi-50countries-combined.txt`
- **Overall Filter Rate:** 88.30%

## Per-Country Results

| Country | Code | Networks Found | Networks Optimized | IPs Matched | Filter Rate | Output File |
|---------|------|----------------|--------------------|-----------|-----------|-----------|
| United States | US | 135,097 | 133,312 | 421,570 | 20.44% | `aggregated-us-only.txt` |
| China | CN | 7,932 | 7,931 | 364,575 | 17.67% | `aggregated-cn-only.txt` |
| India | IN | 14,073 | 14,062 | 92,960 | 4.51% | `aggregated-in-only.txt` |
| Germany | DE | 31,061 | 30,951 | 69,675 | 3.38% | `aggregated-de-only.txt` |
| Russia | RU | 13,485 | 13,260 | 51,118 | 2.48% | `aggregated-ru-only.txt` |
| United Kingdom | GB | 36,564 | 36,482 | 47,404 | 2.30% | `aggregated-gb-only.txt` |
| Thailand | TH | 2,142 | 2,142 | 18,269 | 0.89% | `aggregated-th-only.txt` |
| Vietnam | VN | 2,345 | 2,345 | 44,579 | 2.16% | `aggregated-vn-only.txt` |
| South Korea | KR | 4,218 | 4,181 | 25,099 | 1.22% | `aggregated-kr-only.txt` |
| Brazil | BR | 12,075 | 12,016 | 89,095 | 4.32% | `aggregated-br-only.txt` |
| Taiwan | TW | 2,580 | 2,580 | 22,218 | 1.08% | `aggregated-tw-only.txt` |
| Canada | CA | 18,106 | 18,011 | 35,877 | 1.74% | `aggregated-ca-only.txt` |
| Singapore | SG | 9,921 | 9,914 | 60,573 | 2.94% | `aggregated-sg-only.txt` |
| Italy | IT | 10,153 | 10,135 | 20,781 | 1.01% | `aggregated-it-only.txt` |
| Netherlands | NL | 19,718 | 19,662 | 62,842 | 3.05% | `aggregated-nl-only.txt` |
| Indonesia | ID | 6,965 | 6,964 | 37,190 | 1.80% | `aggregated-id-only.txt` |
| France | FR | 33,718 | 33,700 | 38,135 | 1.85% | `aggregated-fr-only.txt` |
| Venezuela | VE | 1,036 | 1,036 | 10,021 | 0.49% | `aggregated-ve-only.txt` |
| Australia | AU | 11,836 | 11,805 | 21,069 | 1.02% | `aggregated-au-only.txt` |
| Turkey | TR | 3,720 | 3,701 | 21,308 | 1.03% | `aggregated-tr-only.txt` |
| Ukraine | UA | 5,409 | 5,368 | 27,074 | 1.31% | `aggregated-ua-only.txt` |
| Iran | IR | 2,034 | 2,033 | 9,598 | 0.47% | `aggregated-ir-only.txt` |
| Poland | PL | 8,709 | 8,683 | 15,263 | 0.74% | `aggregated-pl-only.txt` |
| Mexico | MX | 4,523 | 4,523 | 23,570 | 1.14% | `aggregated-mx-only.txt` |
| Spain | ES | 11,726 | 11,726 | 15,230 | 0.74% | `aggregated-es-only.txt` |
| Argentina | AR | 3,717 | 3,717 | 28,795 | 1.40% | `aggregated-ar-only.txt` |
| Egypt | EG | 803 | 803 | 4,976 | 0.24% | `aggregated-eg-only.txt` |
| Pakistan | PK | 1,466 | 1,464 | 30,019 | 1.46% | `aggregated-pk-only.txt` |
| Malaysia | MY | 2,789 | 2,789 | 9,499 | 0.46% | `aggregated-my-only.txt` |
| Bulgaria | BG | 2,413 | 2,409 | 4,443 | 0.22% | `aggregated-bg-only.txt` |
| Czechia | CZ | 3,798 | 3,796 | 2,577 | 0.12% | `aggregated-cz-only.txt` |
| Colombia | CO | 2,424 | 2,424 | 10,533 | 0.51% | `aggregated-co-only.txt` |
| United Arab Emirates | AE | 3,959 | 3,959 | 6,359 | 0.31% | `aggregated-ae-only.txt` |
| Romania | RO | 4,203 | 4,196 | 4,308 | 0.21% | `aggregated-ro-only.txt` |
| Kazakhstan | KZ | 1,380 | 1,379 | 4,094 | 0.20% | `aggregated-kz-only.txt` |
| Morocco | MA | 410 | 410 | 6,354 | 0.31% | `aggregated-ma-only.txt` |
| Saudi Arabia | SA | 1,865 | 1,865 | 6,948 | 0.34% | `aggregated-sa-only.txt` |
| South Africa | ZA | 4,049 | 4,037 | 12,747 | 0.62% | `aggregated-za-only.txt` |
| Bangladesh | BD | 3,021 | 3,016 | 12,937 | 0.63% | `aggregated-bd-only.txt` |
| Chile | CL | 2,056 | 2,054 | 8,763 | 0.42% | `aggregated-cl-only.txt` |
| Nigeria | NG | 1,219 | 1,219 | 2,458 | 0.12% | `aggregated-ng-only.txt` |
| Kenya | KE | 951 | 951 | 4,080 | 0.20% | `aggregated-ke-only.txt` |
| Algeria | DZ | 237 | 237 | 2,656 | 0.13% | `aggregated-dz-only.txt` |
| Serbia | RS | 1,049 | 1,049 | 1,749 | 0.08% | `aggregated-rs-only.txt` |
| Peru | PE | 1,235 | 1,234 | 3,147 | 0.15% | `aggregated-pe-only.txt` |
| Sri Lanka | LK | 292 | 292 | 1,205 | 0.06% | `aggregated-lk-only.txt` |
| Iraq | IQ | 727 | 727 | 3,910 | 0.19% | `aggregated-iq-only.txt` |
| Ethiopia | ET | 124 | 124 | 1,486 | 0.07% | `aggregated-et-only.txt` |
| Ghana | GH | 376 | 376 | 887 | 0.04% | `aggregated-gh-only.txt` |
| Belarus | BY | 401 | 401 | 1,534 | 0.07% | `aggregated-by-only.txt` |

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

- **`aggregated.txt`** - 2,062,867 total aggregated IPs from all sources
- **`aggregated-ae-only.txt`** - 6,359 IPs from AE
- **`aggregated-ar-only.txt`** - 28,795 IPs from AR
- **`aggregated-au-only.txt`** - 21,069 IPs from AU
- **`aggregated-bd-only.txt`** - 12,937 IPs from BD
- **`aggregated-bg-only.txt`** - 4,443 IPs from BG
- **`aggregated-br-only.txt`** - 89,095 IPs from BR
- **`aggregated-by-only.txt`** - 1,534 IPs from BY
- **`aggregated-ca-only.txt`** - 35,877 IPs from CA
- **`aggregated-cl-only.txt`** - 8,763 IPs from CL
- **`aggregated-cn-only.txt`** - 364,575 IPs from CN
- **`aggregated-co-only.txt`** - 10,533 IPs from CO
- **`aggregated-cz-only.txt`** - 2,577 IPs from CZ
- **`aggregated-de-only.txt`** - 69,675 IPs from DE
- **`aggregated-dz-only.txt`** - 2,656 IPs from DZ
- **`aggregated-eg-only.txt`** - 4,976 IPs from EG
- **`aggregated-es-only.txt`** - 15,230 IPs from ES
- **`aggregated-et-only.txt`** - 1,486 IPs from ET
- **`aggregated-fr-only.txt`** - 38,135 IPs from FR
- **`aggregated-gb-only.txt`** - 47,404 IPs from GB
- **`aggregated-gh-only.txt`** - 887 IPs from GH
- **`aggregated-id-only.txt`** - 37,190 IPs from ID
- **`aggregated-in-only.txt`** - 92,960 IPs from IN
- **`aggregated-iq-only.txt`** - 3,910 IPs from IQ
- **`aggregated-ir-only.txt`** - 9,598 IPs from IR
- **`aggregated-it-only.txt`** - 20,781 IPs from IT
- **`aggregated-ke-only.txt`** - 4,080 IPs from KE
- **`aggregated-kr-only.txt`** - 25,099 IPs from KR
- **`aggregated-kz-only.txt`** - 4,094 IPs from KZ
- **`aggregated-lk-only.txt`** - 1,205 IPs from LK
- **`aggregated-ma-only.txt`** - 6,354 IPs from MA
- **`aggregated-mx-only.txt`** - 23,570 IPs from MX
- **`aggregated-my-only.txt`** - 9,499 IPs from MY
- **`aggregated-ng-only.txt`** - 2,458 IPs from NG
- **`aggregated-nl-only.txt`** - 62,842 IPs from NL
- **`aggregated-pe-only.txt`** - 3,147 IPs from PE
- **`aggregated-pk-only.txt`** - 30,019 IPs from PK
- **`aggregated-pl-only.txt`** - 15,263 IPs from PL
- **`aggregated-ro-only.txt`** - 4,308 IPs from RO
- **`aggregated-rs-only.txt`** - 1,749 IPs from RS
- **`aggregated-ru-only.txt`** - 51,118 IPs from RU
- **`aggregated-sa-only.txt`** - 6,948 IPs from SA
- **`aggregated-sg-only.txt`** - 60,573 IPs from SG
- **`aggregated-th-only.txt`** - 18,269 IPs from TH
- **`aggregated-tr-only.txt`** - 21,308 IPs from TR
- **`aggregated-tw-only.txt`** - 22,218 IPs from TW
- **`aggregated-ua-only.txt`** - 27,074 IPs from UA
- **`aggregated-us-only.txt`** - 421,570 IPs from US
- **`aggregated-ve-only.txt`** - 10,021 IPs from VE
- **`aggregated-vn-only.txt`** - 44,579 IPs from VN
- **`aggregated-za-only.txt`** - 12,747 IPs from ZA
- **`aggregated-multi-50countries-combined.txt`** - 1,821,557 unique IPs (deduplicated across all countries)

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

