# bao
A worker but built in python
"""
Starter Python background service that:
- Connects to a database using SQLAlchemy
- Queries pending notifications
- Sends email via SMTP (configurable)
- Uses APScheduler for scheduling
- Includes retry logic with tenacity
- Uses logging with rotation


Files included below. Place them in a project folder `email_service/` and install requirements.
"""