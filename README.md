# Ricky Reincarnated

I started this in memory of my friend Ricky, who passed away in 2020. I wanted to make a Slack bot that captured a bit of his personality. This repo has the first Flask routes for that idea.

## Run the prototype

With Python 3 installed:

```sh
python -m pip install Flask
python -m flask --app app run
```

The server listens on localhost. Both routes take form data:

```sh
curl -X POST -d "name=Ricky" http://127.0.0.1:5000/hello
curl -X POST -d "roll=6" http://127.0.0.1:5000/roll
```

`/hello` returns a greeting. `/roll` returns a random number from 1 through the positive integer you pass, or through 6 if you omit it. The Flask app has no Slack installation or conversation handling yet; run it locally.

[MIT license](LICENSE).
