# How to use BingoSurvey

This section details how to use BingoSurvey. Most of the web-interface interactions and menus are obvious, so I'll only touch on them a bit.

## End-User

When you first boot up the server, you'll need to register. The site will open to the login page. Simply click "Register" in the navbar and register. Then, login and you'll be greeted at the index page (which will contain no surveys).

Once there is an active survey, you'll be directed directly to it, and you can begin responding. If there are multiple active surveys, you'll be able to select which one you'd like to open.

## Administration

Everything for administration is done through the command line (for now).
The administration script is located at ``admin/admin.py``. To run the script, use the following command:
```bash
python admin/admin.py
```

You'll be greeted with a menu. Here, you can select to create, update, delete, export results from, or toggle the active status of a survey. Inside each menu, you can back out by pressing either a specific letter or number or the ``Enter`` or ``Return`` key on your keyboard. Just follow the prompts and you'll be good to go. 