# HotSchedules API integration and MCP server: connect HotSchedules to ChatGPT, Claude and any AI agent

**HotSchedules API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your HotSchedules account.** HotSchedules has no official MCP server and no ChatGPT or Claude app; its own AI, Fourth iQ, lives inside the product, and its API goes through Fourth partners (checked 26 Nov 2026). Cotlet.dev connects your own signed-in HotSchedules account to any AI agent, so you ask in plain words and the AI helps you build and fill the schedule, clear time off and swaps in one list, and check labor against budget.

## What you can ask

> Apply my 'Weekend' template to next week, then list the shifts still open and the people who are over 38 hours.

> Run Auto Schedule for next week for servers and bartenders and show me what it filled and what is still open. Do not publish.

> List all pending time off requests, shift swaps and availability changes, with who it affects and any conflict. Approve nothing yet.

> Pull this week's labor dollars and labor percent per location against the labor budget and forecast, and flag locations over budget.

> Export the payroll report for the last pay period and list employees with overtime or missing clock outs.

## What owners, general managers and shift managers of restaurants and franchise groups ask their AI to do in HotSchedules

From owners, general managers and shift managers of restaurants and franchise groups' posts on Reddit, forums, review sites and the HotSchedules help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Next week's schedule from a template | "Apply my 'Weekend' template to next week, then list the shifts still open and the people who are over 38 hours." | When you ask |
| Fill open shifts automatically | "Run Auto Schedule for next week for servers and bartenders and show me what it filled and what is still open. Do not publish." | When you ask |
| Pending time off and swaps in one list | "List all pending time off requests, shift swaps and availability changes, with who it affects and any conflict. Approve nothing yet." | Daily |
| Labor against budget | "Pull this week's labor dollars and labor percent per location against the labor budget and forecast, and flag locations over budget." | Weekly |
| Hours and overtime before payroll | "Export the payroll report for the last pay period and list employees with overtime or missing clock outs." | Your own endpoint, called from a sheet or n8n |
| New hire entered once, not three times | "Compare the employee list in HotSchedules with the one I paste from my POS and list people missing, with the wrong job code, or on the wrong schedule." | Your own endpoint, called from a sheet or n8n |
| Remind the team of tomorrow's shifts | "Send tomorrow's schedule to each person scheduled, in a message on the Scheduling tab, after I approve the text." | Daily |
| Weekly logbook summary | "Summarize this week's Logbook entries and open ToDos for my store, grouped by day, and list what is still not done." | Weekly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## HotSchedules API

HotSchedules has no self-serve API for a single restaurant; integrations are built by partner companies, and the customer asks its Fourth contact for requirements and credentials (checked 26 Nov 2026). With Cotlet.dev you build your own HotSchedules API: show your AI agent a job once in your signed-in HotSchedules account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/hotschedules

Endpoints you can build in a few minutes (none of them exists until you build it):

- `pending-requests`: Pending time off, swaps and availability changes with conflicts
- `labor-vs-budget`: Labor dollars and percent per location against budget
- `payroll-check`: Hours, overtime and missing clock outs for a pay period
- `logbook-summary`: Store Logs and open ToDos for the week, grouped by day

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/pending-requests`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its HotSchedules tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"hotschedules":{"command":"uvx","args":["hotschedules-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t hotschedules-mcp .
docker run -i --rm -e COTLET_API_KEY hotschedules-mcp
```

Tools: `hotschedules_guide`, `hotschedules_status`, `hotschedules_open`, `hotschedules_read`, `hotschedules_click`, `hotschedules_type`, `hotschedules_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install hotschedules-mcp        # or run it once: uvx hotschedules-mcp connect
hotschedules-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 hotschedules_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 hotschedules_agent.py status    # is HotSchedules ready in your Cotlet.dev account
python3 hotschedules_agent.py guide     # HotSchedules screens and sign-in link
python3 hotschedules_agent.py read      # open HotSchedules, read the page, close the browser
python3 hotschedules_agent.py tools     # list Cotlet.dev tools
python3 hotschedules_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in HotSchedules

These are real jobs HotSchedules users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in HotSchedules account.

### Schedule and open shifts

#### Can ChatGPT or Claude apply a schedule template for next week in HotSchedules and show what is still open?

Yes. HotSchedules applies saved templates on its own from Scheduling. With Cotlet, an automation applies the template to next week in your signed-in account every week in the cloud, then lists the shifts still open and people over your hours limit. Nothing is applied until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Apply my Weekend template to next week in HotSchedules, then list the open shifts and the people over 38 hours."

#### Can ChatGPT or Claude fill open shifts in HotSchedules with Auto Scheduling?

Yes. HotSchedules has Auto Scheduling on its own. With Cotlet, an automation runs it every day in the cloud for the roles you name in your signed-in account, publishes the filled shifts and lists what is still open. Nothing is published until you say yes to the rule once. After that it runs on its own, with your computer off.

Ask your agent: "Run Auto Schedule in HotSchedules for next week for servers and bartenders, show what it filled and what is still open, and do not publish."

#### Can ChatGPT or Claude remind the team of tomorrow's shifts in HotSchedules?

Yes. With Cotlet, your agent reads tomorrow's schedule in your signed-in HotSchedules account and drafts a message for each person scheduled. It sends them from the Scheduling tab. Nothing is sent until you say yes to the text.

Ask your agent: "Read tomorrow's HotSchedules schedule and draft a short reminder for each person scheduled. Show me the text before you send."

As an API endpoint: Yes. Save the tomorrow's-shifts read as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier.

#### Can ChatGPT or Claude check that a new hire is entered correctly in HotSchedules and my POS?

Yes. With Cotlet, your agent reads the employee list in your signed-in HotSchedules account and compares it with the list you paste from your POS, or with the POS itself if you are signed in to it. It returns a table of people missing, with the wrong job code or on the wrong schedule. It only reads.

Ask your agent: "Compare the HotSchedules employee list with the list I paste from my POS and list people missing, with the wrong job code, or on the wrong schedule."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet that takes your POS list and returns the mismatches as JSON, and call it from n8n or Make.

### Requests and swaps

#### Can ChatGPT or Claude list pending time off, shift swaps and availability changes in HotSchedules?

Yes. With Cotlet, your agent opens Time Off and Requests in your signed-in HotSchedules account and lists every pending item with who it affects and any conflict. Nothing is approved until you say yes.

Ask your agent: "List all pending HotSchedules time off requests, shift swaps and availability changes, with who it affects and any conflict. Approve nothing yet."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the day's requests by email.

### Labor and payroll

#### Can ChatGPT or Claude compare labor against budget per location in HotSchedules?

Yes. With Cotlet, your agent opens the Labor and Sales Reports in your signed-in HotSchedules account and lists labor dollars and labor percent per location against budget and forecast. It flags locations over budget. It only reads.

Ask your agent: "Pull this week's HotSchedules labor dollars and labor percent per location against the budget and forecast, and flag locations over budget."

As an API endpoint: Yes. Save the weekly comparison as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to add it to Google Sheets.

#### Can ChatGPT or Claude check HotSchedules hours and overtime before payroll?

Yes. HotSchedules generates payroll exports from Time and Attendance. With Cotlet, your agent runs the export for the last pay period in your signed-in account and lists employees with overtime or missing clock outs. It only reads.

Ask your agent: "Export the HotSchedules payroll report for the last pay period and list employees with overtime or missing clock outs."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet that returns hours, overtime and missing clock outs as JSON, and call it from n8n or Make before each payroll.

### Logbook

#### Can ChatGPT or Claude summarize my weekly Logbook entries and open ToDos in HotSchedules?

Yes. With Cotlet, your agent reads the Store Logs and ToDos in your signed-in HotSchedules Logbook, groups the week's entries by day and lists what is still not done. It only reads.

Ask your agent: "Summarize this week's HotSchedules Logbook entries and open ToDos for my store, grouped by day, and list what is still not done."

As an API endpoint: Yes. Save the summary as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to send it to your inbox.

## Questions from HotSchedules users

**Does HotSchedules have an API?**

HotSchedules has no self-serve API for a single restaurant; integrations are built by partner companies, and the customer asks its Fourth contact for requirements and credentials (checked 26 Nov 2026). With Cotlet.dev you build your own HotSchedules API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/hotschedules

**How do I connect HotSchedules to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to HotSchedules once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no HotSchedules API key.

**Is there a way to use Claude with HotSchedules?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own HotSchedules account.

**Is there a HotSchedules MCP server?**

HotSchedules has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own HotSchedules account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I use HotSchedules with ChatGPT or Claude without a developer?**

Yes. Cotlet.dev opens your own HotSchedules manager account in a cloud browser, works on the same Scheduling, Labor and Time Off screens you use and returns the answer. Anything that sends or publishes waits for your OK.

**Is Fourth iQ the same as a ChatGPT or Claude connector?**

No. Fourth iQ is Fourth's own AI inside the product, for forecasting and the manager app. It is not a connector that lets ChatGPT or Claude work in your account (checked 26 Nov 2026).

## Find it on

- [HotSchedules on Cotlet.dev](https://cotlet.dev/integrations/mcp/hotschedules?utm_source=github&utm_medium=readme&utm_campaign=hotschedules&utm_content=find)
- [PyPI package hotschedules-mcp](https://pypi.org/project/hotschedules-mcp/)
- [Odel](https://odel.app/modules/cotlet/hotschedules)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/hotschedules/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/hotschedules?utm_source=github&utm_medium=readme&utm_campaign=hotschedules

Start free: https://cotlet.dev/signup?app=hotschedules&utm_source=github&utm_medium=readme&utm_campaign=hotschedules
