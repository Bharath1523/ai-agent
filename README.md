# AI Reception Agent - Voice Call Handler

An AI-powered receptionist system built with Django that answers voice calls, converts speech to text, and stores the conversation in a database.

## Features

- 📞 **Voice Call Handling**: Receives and answers incoming calls via Twilio
- 🎤 **Speech-to-Text**: Automatically transcribes voice calls to text (Twilio callback + local SpeechRecognition fallback)
- 💾 **Database Storage**: Stores call records and transcriptions in Django database
- 📊 **Admin Interface**: Django admin panel to view and manage call records
- 🔌 **REST API**: API endpoints to retrieve call data and transcriptions

## Architecture

1. **Incoming Call**: Twilio receives the call and sends a webhook to Django
2. **Call Answering**: Django responds with TwiML to answer and record the call
3. **Recording**: Twilio records the call with transcription enabled
4. **Transcription**: 
   - Twilio sends transcription callbacks when enabled **or**
   - The server downloads the recording and uses Google Speech via `SpeechRecognition`
5. **Storage**: Django stores call records and transcriptions in the database

## Prerequisites

- Python 3.8 or higher
- Twilio account (sign up at https://www.twilio.com)
- A Twilio phone number with voice capabilities
- ngrok or similar tool for local development (to expose your local server to Twilio)

## Installation

1. **Clone the repository and navigate to the project directory**

2. **Create a virtual environment** (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**:
```bash
pip install -r requirements.txt
```

4. **Set up environment variables**:
   - Copy `.env.example` to `.env`
   - Fill in your Twilio credentials:
     ```
     TWILIO_ACCOUNT_SID=your-account-sid
     TWILIO_AUTH_TOKEN=your-auth-token
     TWILIO_PHONE_NUMBER=+1234567890
     SECRET_KEY=your-django-secret-key
     ```

5. **Run migrations**:
```bash
python manage.py migrate
```

6. **Create a superuser** (optional, for admin access):
```bash
python manage.py createsuperuser
```

7. **Start the development server**:
```bash
python manage.py runserver
```

## Twilio Setup

1. **Get your Twilio credentials**:
   - Go to https://www.twilio.com/console
   - Copy your Account SID and Auth Token
   - Get a phone number with voice capabilities

2. **Configure webhook URL**:
   - For local development, use ngrok to expose your local server:
     ```bash
     ngrok http 8000
     ```
   - In your Twilio console, go to Phone Numbers → Manage → Active Numbers
   - Click on your phone number
   - Under "Voice & Fax", set the webhook URL to:
     ```
     https://your-ngrok-url.ngrok.io/api/calls/incoming/
     ```
   - Set HTTP method to POST

3. **Enable transcription (recommended)**:
   - Twilio transcription is automatically enabled in the code
   - Make sure your Twilio account has transcription capabilities enabled

4. **Local fallback transcription**:
   - When Twilio transcription is unavailable, the server downloads the recording and uses the Google Web Speech API through the `SpeechRecognition` package.
   - This requires outbound internet access (no API key needed).
   - Ensure your Twilio credentials are valid so that recordings can be downloaded.

## API Endpoints

### Webhook Endpoints (for Twilio)
- `POST /api/calls/incoming/` - Handle incoming calls
- `POST /api/calls/status/` - Handle call status updates
- `POST /api/calls/recording-callback/` - Handle recording completion
- `POST /api/calls/transcription-callback/` - Handle transcription completion

### API Endpoints (for retrieving data)
- `GET /api/calls/` - Get list of all call records
- `GET /api/calls/<call_sid>/` - Get detailed information about a specific call

## Database Models

### CallRecord
Stores information about each call:
- Call SID, account SID
- From/To phone numbers
- Call status, direction
- Start/end times, duration
- Recording URL

### Transcription
Stores transcribed text from calls:
- Links to CallRecord
- Transcription text
- Status, language, confidence score
- Timestamps

## Usage

1. **Make a call** to your Twilio phone number
2. **The system will**:
   - Answer the call automatically
   - Greet the caller
   - Record the message (up to 60 seconds)
   - Transcribe the audio to text
   - Store everything in the database

3. **View call records**:
   - Access Django admin at `http://localhost:8000/admin/`
   - Or use the API endpoints to retrieve call data

## Example API Response

```json
{
  "calls": [
    {
      "call_sid": "CA1234567890",
      "from_number": "+1234567890",
      "to_number": "+0987654321",
      "call_status": "completed",
      "call_start_time": "2024-01-15T10:30:00Z",
      "duration_seconds": 45,
      "transcriptions": [
        {
          "text": "Hello, I would like to schedule an appointment.",
          "status": "completed",
          "language": "en-US",
          "created_at": "2024-01-15T10:30:45Z"
        }
      ]
    }
  ]
}
```

## Development

### Running Tests
```bash
python manage.py test
```

### Accessing Admin Panel
1. Create a superuser: `python manage.py createsuperuser`
2. Visit: `http://localhost:8000/admin/`
3. Login and view Call Records and Transcriptions

## Production Deployment

Before deploying to production:

1. Set `DEBUG = False` in `settings.py`
2. Configure proper `ALLOWED_HOSTS`
3. Use a production database (PostgreSQL recommended)
4. Set up proper SSL/HTTPS (required for Twilio webhooks)
5. Use environment variables for all sensitive data
6. Set up proper logging and monitoring

## Troubleshooting

- **Calls not being received**: Check that your webhook URL is correctly configured in Twilio and accessible
- **Transcriptions not appearing**: Verify that transcription is enabled in your Twilio account
- **Fallback transcription empty**: Check logs for `SpeechRecognition` errors and ensure the recording URL is reachable (requires valid Twilio credentials and internet access for Google Speech)
- **Database errors**: Run `python manage.py migrate` to ensure all migrations are applied

## License

This project is open source and available under the MIT License.

## Support

For issues related to:
- **Django**: Check Django documentation
- **Twilio**: Check Twilio documentation and console
- **This project**: Open an issue in the repository

