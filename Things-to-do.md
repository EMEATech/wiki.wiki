# A general brain dump of things we could do for EMEATech

- A better job board. At the moment, nearly all jobs I see advertised across most platforms are US-specific. When I see ones that could be interesting to EMEA people (usually remote, but sometimes for a specific EMEA country), I add them to https://emeatech.org using the Slack bot. This could rather be a proper job board with a database, filters, etc (though still preferably very simple / minimalist).

- More information on visas, travel, etc. There are often things that people know about travelling to specific places (e.g. getting super saver tickets to Switzerland, specific night trains that aren't available online, or are hard to find, but are useful to know about, the Dutch startup visa, etc etc). We should add more information we know and encourage anyone with relevant personal experiences to contribute too -- and adding links to existing blogs etc that are high quality. This stuff is generally hard to find on Google as there is so much content marketing in the same space.

- More information on things like salary negotiation, avg. salary for job type, etc. It would be nice to have some way for anonymously sourcing the data.

- Probably lots more.

## Implementation options

### DevOps

Do we want to rent a small server to run stuff (e.g., the telegram bot)?

### DB

We could use something like [airtable](https://www.airtable.com/) for inserting and reading both info related to job board and to salary stuff.

### Website

I [Angelo] like the mkdocs solution for creating the website. Do we want to have some GitHub pipeline for automatically building the site? We could than do things like, at every hour read from the db, collect the job info, create a static page and serve it via GitHub.
