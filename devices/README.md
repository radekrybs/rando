# Layer 4: Open Source Medical Devices

Open source hardware and firmware designs for essential medical devices. Each device is designed for manufacturability in low-resource settings while meeting international safety standards.

## Design Principles

1. **Safety first**: Every design includes failure mode analysis and safety testing protocols
2. **Low cost**: Target 10-50x cost reduction vs. commercial equivalents
3. **Manufacturable**: Designed for production with commonly available tools and components
4. **Repairable**: Modular design, standard connectors, available spare parts
5. **Interoperable**: Every device communicates via FHIR (Observation, Device resources)
6. **Certifiable**: Documentation structured for regulatory submission (FDA, CE, WHO PQ)

## Devices

### `vital-signs-monitor/`
Continuous monitoring of core vital signs.

**Measurements:**
- Pulse oximetry (SpO2)
- Heart rate
- Non-invasive blood pressure (NIBP)
- Temperature (infrared)
- Respiratory rate (impedance)

**Design:**
- ESP32 or STM32 microcontroller
- Medical-grade SpO2 sensor (MAX30102 or Maxim analog front-end)
- BLE + WiFi connectivity
- Rechargeable battery (8+ hours)
- 3D-printable enclosure
- Estimated BOM cost: $25-50 USD

### `portable-ultrasound/`
Low-cost portable ultrasound probe.

**Capabilities:**
- B-mode imaging
- Linear and convex probe options
- USB/WiFi connection to tablet or phone
- Basic measurements (distance, area)
- Image storage in DICOM format

**Design:**
- FPGA-based beamformer (Lattice ECP5 or similar)
- PZT transducer array
- USB-C interface with display on mobile device
- Estimated BOM cost: $200-500 USD

### `point-of-care-lab/`
Rapid diagnostic testing at the point of care.

**Tests supported:**
- Lateral flow immunoassay reader (malaria, HIV, pregnancy, COVID)
- Basic blood chemistry (glucose, hemoglobin, creatinine)
- Urinalysis strip reader

**Design:**
- Camera-based lateral flow reader (smartphone or dedicated)
- Electrochemical sensor interface for blood chemistry
- ML-based result interpretation
- Estimated BOM cost: $30-100 USD

### `infusion-pump/`
Gravity-assisted smart infusion pump.

**Features:**
- Drip rate monitoring and alerting
- Dose calculation
- Occlusion detection
- Drug library with safety limits
- Battery powered (12+ hours)

**Design:**
- Optical drip sensor
- Stepper motor for rate control
- Safety-critical firmware (MISRA-C compliant)
- Estimated BOM cost: $50-150 USD

### `firmware/`
Shared firmware libraries for all Oshi devices.

- **oshi-hal**: Hardware abstraction layer (multi-MCU support)
- **oshi-ble**: Bluetooth LE health profiles (IEEE 11073)
- **oshi-fhir-lite**: Lightweight FHIR resource serialization for MCUs
- **oshi-safety**: Watchdog, self-test, and fault detection framework
- **oshi-ota**: Secure over-the-air firmware updates

### `certification-guides/`
Regulatory pathway documentation and templates.

- FDA 510(k) submission templates
- CE marking (MDR) technical documentation
- WHO Prequalification guidance
- Risk management file templates (ISO 14971)
- Design history file templates (FDA 820)
- Biocompatibility testing plans (ISO 10993)
- Electrical safety testing (IEC 60601-1)
- Software lifecycle documentation (IEC 62304)

## Safety Warning

**These designs are provided for educational and development purposes.** Medical devices must undergo rigorous testing, validation, and regulatory approval before clinical use. Always consult with regulatory experts and clinical engineers before manufacturing or deploying any medical device.

## Contributing

We especially welcome contributions from:
- Biomedical engineers
- Electrical engineers with medical device experience
- Firmware developers (embedded C/Rust)
- Regulatory affairs specialists
- Clinical engineers who understand real-world device needs
