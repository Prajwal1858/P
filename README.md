Here is the code required to be put in your Arduino UNO to make the signal lights go green using the acoustic waves or frequency
/*
 * Project: Signal Automation for Vehicles in Emergency Using Siren Frequency
 * Microcontroller: Arduino Uno / Nano
 */

// Pin Definitions
const int soundSensorPin = A0;  // Analog pin connected to microphone sensor (MAX9814 / KY-038)[span_1](start_span)[span_1](end_span)
const int greenLedPin = 8;      // Approaching lane: Green Light / Relay 1[span_2](start_span)[span_2](end_span)
const int redLedPin = 9;        // Cross traffic: Red Light / Relay 2[span_3](start_span)[span_3](end_span)
const int yellowLedPin = 10;    // Transition: Yellow Light / Relay 3[span_4](start_span)[span_4](end_span)

// Calibration Parameters
const int soundThreshold = 650;           // Adjust based on your ambient noise testing[span_5](start_span)[span_5](end_span)
const unsigned long triggerDuration = 2000; // Siren must be detected continuously for 2 seconds[span_6](start_span)[span_6](end_span)
const unsigned long clearanceTime = 10000;  // Duration (10 seconds) the signal stays green for the emergency vehicle[span_7](start_span)[span_7](end_span)

unsigned long sirenStartTime = 0;
bool emergencyActive = false;

void setup() {
  // 1. INPUT SETUP
  pinMode(soundSensorPin, INPUT);

  // 2. OUTPUT SETUP
  pinMode(greenLedPin, OUTPUT);
  pinMode(redLedPin, OUTPUT);
  pinMode(yellowLedPin, OUTPUT);

  // Set Default State: Normal Operation (Cross Traffic Red ON)[span_8](start_span)[span_8](end_span)
  digitalWrite(greenLedPin, LOW);
  digitalWrite(yellowLedPin, LOW);
  digitalWrite(redLedPin, HIGH);

  Serial.begin(9600);
}

void loop() {
  // If an emergency sequence is already running, skip listening until it finishes[span_9](start_span)[span_9](end_span)
  if (emergencyActive) {
    return;
  }

  // --- INPUT STAGE ---
  // Read analog value from the sound sensor
  int sensorValue = analogRead(soundSensorPin);
  Serial.print("Audio Level: ");
  Serial.println(sensorValue);

  // --- PROCESSING STAGE ---
  // Check if sound level exceeds the siren threshold[span_10](start_span)[span_10](end_span)
  if (sensorValue > soundThreshold) {
    if (sirenStartTime == 0) {
      sirenStartTime = millis(); // Start tracking continuous sound duration[span_11](start_span)[span_11](end_span)
    } else if (millis() - sirenStartTime >= triggerDuration) {
      // Siren confirmed for the required duration[span_12](start_span)[span_12](end_span)!
      emergencyActive = true;
      
      // --- OUTPUT STAGE ---
      executeEmergencySequence();
    }
  } else {
    // Reset timer immediately if sound drops below threshold[span_13](start_span)[span_13](end_span)
    sirenStartTime = 0;
  }

  delay(50); // Small sampling delay for system stability[span_14](start_span)[span_14](end_span)
}

void executeEmergencySequence() {
  Serial.println("Emergency Siren Confirmed! Activating Clear Corridor...");[span_15](start_span)[span_15](end_span)

  // Step 1: Yellow Warning Transition (2 seconds)[span_16](start_span)[span_16](end_span)
  digitalWrite(redLedPin, LOW);
  digitalWrite(yellowLedPin, HIGH);
  delay(2000);
  digitalWrite(yellowLedPin, LOW);

  // Step 2: Switch Approaching Lane to GREEN, Cross Traffic to RED[span_17](start_span)[span_17](end_span)
  digitalWrite(greenLedPin, HIGH);
  digitalWrite(redLedPin, LOW);
  
  // Keep the corridor open for the emergency vehicle to pass[span_18](start_span)[span_18](end_span)
  delay(clearanceTime);

  // Step 3: Return to Normal Traffic Cycle (Yellow transition back to Red)[span_19](start_span)[span_19](end_span)
  digitalWrite(greenLedPin, LOW);
  digitalWrite(yellowLedPin, HIGH);
  delay(2000);
  digitalWrite(yellowLedPin, LOW);
  digitalWrite(redLedPin, HIGH);

  // Reset states[span_20](start_span)[span_20](end_span)
  emergencyActive = false;
  sirenStartTime = 0;
  Serial.println("Resuming normal traffic operations.");[span_21](start_span)[span_21](end_span)
}
