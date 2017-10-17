# Pybossa

- Has [web push notifications for users.](http://docs.pybossa.com/en/latest/customizing.html#web-push-notifications)
- A [PYBOSSA webhook server to analyze your own project in real-time](https://github.com/Scifabric/webhooks) exists.
- [Model of a task run](https://github.com/Scifabric/pybossa/blob/master/pybossa/model/task_run.py)

## Creating a project

- Setup [Pybossa](http://docs.pybossa.com/en/latest/vagrant_pybossa.html)
- Setup the [Pybossa command line client](https://github.com/Scifabric/pbs) (py2 only).
  - pbs create_project
  - pbs add_tasks --tasks-file test-data.json 
  - pbs update_project --watch

## Build

```sh
browserify -t debowerify main.js -o bundle.js
```

## Todos

- connect with context broker
- write pybossa sdk

## Widget with Jassa-UI

- [Jassa-UI-Angular](https://github.com/GeoKnow/Jassa-UI-Angular/tree/master/jassa-ui-angular-core)
