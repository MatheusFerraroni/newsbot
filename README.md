# News search to CSV

The robot searches AP News or the Los Angeles Times in a browser and saves a dated collection of headlines, descriptions and images. Each site has its own search and pagination logic. Both use [the same exporter](browser.py).

## Choose a source and a date window

[The example work item](inputs/workitem.json) searches for `brasil` in `World & Nation` over 12 calendar months, including the current month. A value of 1 starts on the first day of this month. Category labels depend on the site.

| Robocorp task | Site | Example category |
|---|---|---|
| `task_latimes` | [Los Angeles Times adapter](latimes.py) | `World & Nation` |
| `task_appnews` | [AP News adapter](app_news.py) | `STORIES` |

Use the environment in [conda.yaml](conda.yaml), an installed browser and a Robocorp input work item with `phrase`, `months` and `category` in its payload. Select one task to match the category. For example, in the configured environment run `python -m robocorp.tasks run tasks.py -t task_latimes`. The [robot configuration](robot.yaml) runs the task file without a source filter. The standalone `main.py` uses hardcoded examples and ends in a debugger.

## Inspect a collection

Look under `output/<site>/<timestamp>/` for `data.csv` and numbered JPEG files. The CSV includes the image description and expected filename even when the image is unavailable. Check the files and logs before treating the collection as complete. A changed page layout can stop pagination early. Follow each publisher's terms when collecting or reusing material.

[Apache License 2.0](LICENSE)
