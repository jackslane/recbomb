# recbomb

#include <Wire.h>

const int MPU = 0x68;

int16_t AcX, AcY, AcZ;

const int ledVermelho = 6;
const int ledVerde = 7;
const int ledAzul = 10;

const float ANGULO_MAX = 30.0;
const float SUAVIZACAO = 0.2;

const bool INVERTER = false;
const bool ANODO_COMUM = false;

float anguloSuave = 0;

void setup()
{
  Serial.begin(115200);

  // SDA = GPIO 4 e SCL = GPIO 5
  Wire.begin(4, 5);

  Wire.beginTransmission(MPU);
  Wire.write(0x6B);
  Wire.write(0);
  Wire.endTransmission(true);

  pinMode(ledVermelho, OUTPUT);
  pinMode(ledVerde, OUTPUT);
  pinMode(ledAzul, OUTPUT);
}

void loop()
{
  Wire.beginTransmission(MPU);
  Wire.write(0x3B);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU, 6, true);

  AcX = (Wire.read() << 8) | Wire.read();
  AcY = (Wire.read() << 8) | Wire.read();
  AcZ = (Wire.read() << 8) | Wire.read();

  float outros = sqrt((float)AcY * AcY + (float)AcZ * AcZ);
  float angulo = atan2((float)AcX, outros) * 180.0 / PI;

  anguloSuave += SUAVIZACAO * (angulo - anguloSuave);

  float a = constrain(anguloSuave, -ANGULO_MAX, ANGULO_MAX);
  float t = (a + ANGULO_MAX) / (2.0 * ANGULO_MAX);

  if (INVERTER) t = 1.0 - t;

  float s = t * 4.0;
  int vermelho, verde, azul;

  if (s < 1.0) {
    vermelho = 255;
    verde = s * 255;
    azul = 0;
  } else if (s < 2.0) {
    vermelho = (2.0 - s) * 255;
    verde = 255;
    azul = 0;
  } else if (s < 3.0) {
    vermelho = 0;
    verde = 255;
    azul = (s - 2.0) * 255;
  } else {
    vermelho = 0;
    verde = (4.0 - s) * 255;
    azul = 255;
  }

  if (ANODO_COMUM) {
    vermelho = 255 - vermelho;
    verde = 255 - verde;
    azul = 255 - azul;
  }

  analogWrite(ledVermelho, vermelho);
  analogWrite(ledVerde, verde);
  analogWrite(ledAzul, azul);

  Serial.print("Angulo = ");
  Serial.print(anguloSuave);
  Serial.print(" R = ");
  Serial.print(vermelho);
  Serial.print(" G = ");
  Serial.print(verde);
  Serial.print(" B = ");
  Serial.println(azul);

  delay(10);
}
