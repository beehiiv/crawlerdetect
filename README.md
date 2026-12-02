# crawlerdetect

[![CircleCI](https://circleci.com/gh/x-way/crawlerdetect.svg?style=svg)](https://circleci.com/gh/x-way/crawlerdetect)
[![PkgGoDev](https://pkg.go.dev/badge/github.com/x-way/crawlerdetect)](https://pkg.go.dev/github.com/x-way/crawlerdetect)

## About
**crawlerdetect** is a Go version of PHP class @[CrawlerDetect](https://github.com/JayBizzle/Crawler-Detect). 

It helps to detect bots/crawlers/spiders via the user agent and other HTTP-headers. Currently able to detect 1,000's of bots/spiders/crawlers.

## Installation

`go get github.com/x-way/crawlerdetect`

## Basic Usage
```
import "fmt"
import "github.com/x-way/crawlerdetect"

func main() {
    uastring := "curl/7.54.0"
    if crawlerdetect.IsCrawler(uastring) {
        fmt.Println("Found a crawler")
    }
}
```

## beehiiv fork
This is beehiiv's fork of [x-way/crawlerdetect](https://github.com/x-way/crawlerdetect), published as `github.com/beehiiv/crawlerdetect`.

| Tag | Contents |
| --- | --- |
| `v0.2.28-1` | upstream `v0.2.28` + 6 patterns (`Claude-User`, `GitLab\/`, `GoogleMessages`, `InternetMeasurement`, `Mailpit\/`, `odin\.com`) |
| `v0.3.0` | upstream `v0.2.33` (already includes those 6 patterns) |

Upstream syncs are tagged with a new minor version:
- not `v0.2.33-1`: a `-N` suffix is a semver pre-release, so it sorts below `v0.2.33` and `@latest` skips it.
- not `v0.2.34`: it would collide with upstream's next tag.

## Contributing
The patterns and testcases are synced from the PHP repo.
If you find a bot/spider/crawler user agent that crawlerdetect fails to detect, please submit a pull request with the regex pattern and a testcase to the [upstream PHP repo](https://github.com/JayBizzle/Crawler-Detect).
