import speech_recognition as sr
import pyttsx3
import datetime
import webbrowser
import os
import sys

class Jarvis:
    def __init__(self):
        # Initialize text-to-speech engine
        self.engine = pyttsx3.init()
        self.engine.setProperty('rate', 180)  # Speed of speech
        self.engine.setProperty('volume', 0.9)  # Volume (0.0 to 1.0)
        
        # Initialize speech recognizer
        self.recognizer = sr.Recognizer()
        
        # Wake word
        self.name = "Jarvis"
        
    def speak(self, text):
        """Convert text to speech"""
        print(f"JARVIS: {text}")
        self.engine.say(text)
        self.engine.runAndWait()
        
    def listen(self):
        """Listen for voice commands"""
        with sr.Microphone() as source:
            print("Listening...")
            self.recognizer.adjust_for_ambient_noise(source, duration=0.5)
            try:
                audio = self.recognizer.listen(source, timeout=5)
                command = self.recognizer.recognize_google(audio)
                print(f"You: {command}")
                return command.lower()
            except sr.UnknownValueError:
                return ""
            except sr.RequestError:
                self.speak("Sorry sir, my speech service is down")
                return ""
            except Exception as e:
                return ""
    
    def get_time(self):
        """Get current time"""
        now = datetime.datetime.now()
        time_str = now.strftime("%I:%M %p")
        return f"The time is {time_str}"
    
    def get_date(self):
        """Get current date"""
        now = datetime.datetime.now()
        date_str = now.strftime("%B %d, %Y")
        return f"Today is {date_str}"
    
    def search_web(self, query):
        """Search the web"""
        url = f"https://www.google.com/search?q={query}"
        webbrowser.open(url)
        return f"Searching for {query}"
    
    def open_application(self, app_name):
        """Open applications"""
        apps = {
            'notepad': 'notepad.exe',
            'calculator': 'calc.exe',
            'browser': 'chrome.exe',
        }
        
        if app_name in apps:
            try:
                os.system(apps[app_name])
                return f"Opening {app_name}"
            except:
                return f"Unable to open {app_name}"
        else:
            return f"I don't know how to open {app_name}"
    
    def process_command(self, command):
        """Process voice commands"""
        
        if not command:
            return
        
        # Greetings
        if any(word in command for word in ['hello', 'hi', 'hey']):
            self.speak("Hello sir, how may I assist you?")
        
        # Time
        elif 'time' in command:
            self.speak(self.get_time())
        
        # Date
        elif 'date' in command:
            self.speak(self.get_date())
        
        # Search
        elif 'search' in command or 'google' in command:
            self.speak("What should I search for?")
            query = self.listen()
            if query:
                self.speak(self.search_web(query))
        
        # Open website
        elif 'open youtube' in command:
            webbrowser.open("https://www.youtube.com")
            self.speak("Opening YouTube")
        
        elif 'open google' in command:
            webbrowser.open("https://www.google.com")
            self.speak("Opening Google")
        
        # Open applications
        elif 'open' in command:
            app = command.replace('open', '').strip()
            self.speak(self.open_application(app))
        
        # Exit
        elif any(word in command for word in ['exit', 'quit', 'bye', 'goodbye']):
            self.speak("Goodbye sir, have a great day")
            sys.exit()
        
        # Introduction
        elif 'who are you' in command or 'what are you' in command:
            self.speak("I am Jarvis, your personal AI assistant. I'm here to help you with various tasks.")
        
        # Default response
        else:
            self.speak("I'm not sure how to help with that yet, but I'm learning")
    
    def run(self):
        """Main loop"""
        self.speak(f"Good {'morning' if datetime.datetime.now().hour < 12 else 'afternoon' if datetime.datetime.now().hour < 18 else 'evening'}, sir. {self.name} at your service.")
        
        while True:
            try:
                command = self.listen()
                if command:
                    self.process_command(command)
            except KeyboardInterrupt:
                self.speak("Shutting down")
                break
            except Exception as e:
                print(f"Error: {e}")
                continue

if __name__ == "__main__":
    jarvis = Jarvis()
    jarvis.run()
