# SENTINEL — Speaker Script
**ICA Engineering IT Innovation Pitch Competition 2026**
*Estimated delivery time: ~7–8 minutes total*

---

## SLIDE 1 — SENTINEL (Title)
*~60 seconds*

Right now, AusNet operates over 200 zone substations across Victoria — and not a single one of them has anyone in it.

They're unmanned. They run 24/7. And the electricity flowing through them powers hospitals, rail networks, and water treatment plants.

Those substations make decisions in milliseconds — trip a breaker, isolate a fault, protect a transformer. So does Volt Typhoon. That's the Chinese state-sponsored group that the Australian Signals Directorate confirmed is pre-positioned inside Australian energy OT networks right now, today, waiting.

The question is: when the network goes down and Volt Typhoon sends the signal — who decides first?

SENTINEL does. And it never needs to phone home to find out what to do.

---

## SLIDE 2 — How AusNet's 200+ Substations Are Protected Today
*~90 seconds*

To understand why SENTINEL matters, you need to understand exactly how protection works right now.

Every AusNet substation communicates over DNP3 and Modbus — protocols from the 1990s — running across a corporate WAN back to a centralised operations centre in Cremorne. There is zero on-site intelligence. The RTUs at each substation transmit data only. They don't think. They don't decide. They just report.

When something goes wrong, a SCADA alarm fires, an email or SMS goes to an on-call technician, and that technician gets in a car and drives. Minimum 30 minutes. Often 120. All audit trails live in a centralised SCADA database — which, of course, is network-accessible.

That architecture has three specific gaps — and they're not opinions. They're named in the ASD's CI Fortify directive published this year.

**Gap one:** if the network is severed — which is the first thing any sophisticated attacker does — central SCADA goes completely blind. 200+ substations have zero visibility or control. The security system fails exactly when it's most needed.

**Gap two:** Volt Typhoon and APT40 have already pre-positioned inside Australian energy OT networks. If the SCADA master node at Cremorne is compromised, every IP-connected substation is compromised simultaneously. One server. 200+ sites. At once.

**Gap three:** when an anomaly fires at 2am at a remote substation, a technician is 30 to 120 minutes away. Transformer damage — the kind that costs millions and takes months to replace — is irreversible within hours.

Those aren't edge cases. CI Fortify explicitly mandates solutions to all three.

---

## SLIDE 3 — How SENTINEL Changes This
*~2 minutes*

SENTINEL's architectural principle is this: no node depends on any other node, server, or network connection to make its safety decision.

Look at the table. Go through each scenario.

**Network severed?** SCADA is blind. SENTINEL never needed the network. The TFLite model runs on the ESP32-S3 chip itself. Decision made locally. No connection required.

**Sensor reading spoofed?** SCADA accepts a false "normal" because it's reading a single value. SENTINEL cross-checks five channels simultaneously — PT100 winding temperature, clip-on current transformer, SF6 pressure transducer, ADXL345 vibration, and ambient humidity. If temperature spikes to 94°C while current is only 14 amps and ambient is 22°C, that's physically impossible. The model knows it. No human has to be involved.

**Master node compromised?** In SCADA — all 200+ sites are exposed at once. In SENTINEL — each node decides alone. Compromise one node and you've compromised one node.

Now — the row I want you to focus on. **Malicious remote reset sent.**

This is the actual attack. Volt Typhoon compromises the Cremorne master node. From there, they send a single command: reset. Unlock. Disable. In SCADA, that command executes across all 200+ substations simultaneously. Game over.

In SENTINEL — the command never arrives.

Here's why. LoRa, the radio we use to send alerts, is transmit-only. SENTINEL has no IP address. No inbound port. No command channel. There is literally nothing for an attacker to connect to.

But let's say the attacker physically gets to the cabinet. Even standing there, software reset is disabled. Restoring a SENTINEL node requires a physical NFC badge swipe AND a rotating daily PIN that changes every 24 hours. The attacker would need to personally visit every one of 200+ substations. One at a time. With the right badge. And a PIN that's already expired.

That's not a security policy. That's physics.

---

## SLIDE 4 — Three Documents Create This Market
*~75 seconds*

Some innovations create a market through product-market fit. This one has a different situation — the market was created by law before we built a line of code.

Three documents. Each one mandatory.

**The SOCI Act 2018** — federal law. It requires every responsible entity for critical infrastructure to implement a Critical Infrastructure Risk Management Program. AusNet is a listed responsible entity for Victoria's electricity distribution assets. Compliance is not optional.

**CI Fortify — published by the Australian Signals Directorate in 2025.** This document names Volt Typhoon. It names APT40. And it contains one sentence that makes SENTINEL not just useful but required: *"Isolate vital OT from all networks for 3 months while maintaining critical services."* SENTINEL satisfies this by design. LoRa is outbound-only. No IP address. No inbound interface. Isolation is the default state.

**The ASIO Annual Threat Assessment 2025** documents state-sponsored actors as Australia's most serious espionage threat — and specifically names active pre-positioning in critical infrastructure.

Here's the gap statement that matters for this room: no existing commercial OT security product satisfies the CI Fortify isolation mandate at unmanned edge nodes for under $100 per node.

SENTINEL does. $97.

---

## SLIDE 5 — We Have a Working Node. Here's the Demo.
*~90 seconds*

Everything I've described is built and running. Let me show you.

**Step one.** The node is live on the bench. Five sensor channels reading in real time. Temperature 22°C. Load current 14 amps. All green. This is running on 80 milliwatts. No server. No network.

**Step two.** I inject a false temperature reading — 94°C. That's physically impossible at 14 amps on a 22°C ambient day. A single-channel system accepts it. SENTINEL's multi-channel model knows something is wrong before I finish typing.

**Step three.** TFLite flags the cross-channel inconsistency in under 200 milliseconds. The relay trips. The LED fires. *200 milliseconds. On a ten-dollar chip.*

**Step four.** A LoRa packet fires to the depot laptop — node ID, anomaly type, timestamp. The technician doesn't need to drive out blind. They know which node, what happened, and exactly when.

**Step five.** I try a software reset. Rejected. NFC badge plus rotating PIN required. Physical presence is mandatory. The event is logged to on-device flash — immutable, air-gapped, no network required. *The only person in the world who can restore that node just had to show up.*

Total bill of materials: $97 per node. 200 substations — that's under $20,000 for the full AusNet deployment.

The same hardware, with a different trained model, extends directly to CSL Seqirus bioreactors and Incitec Pivot ammonium nitrate reactors. Same chip, same radio, different sensor signatures.

Our ask is one conversation — with AusNet's OT security team. We have a working node, a compliance argument they can take directly to their board, and a price point that makes a pilot trivially easy to approve.

Thank you.

---

*Total: ~7–8 minutes. Allow 2–3 minutes for Q&A.*

**Likely Q&A questions to prepare for:**

- *"What stops the ESP32-S3 from being tampered with physically?"* — IP67 rated enclosure, tamper-evident seals, event logged to flash on any physical intrusion attempt.
- *"How does the TFLite model get updated if it needs retraining?"* — Firmware update requires the same physical NFC + PIN authentication. No OTA update path.
- *"What's the false positive rate?"* — Multi-channel cross-validation dramatically reduces false positives versus single-sensor systems. Can share test data.
- *"Why LoRa and not cellular?"* — LoRa operates at 915MHz / AS923 band, penetrates metal enclosures, has no SIM dependency, and — critically — has no inbound command capability by design.
- *"Is this SOCI Act compliant or just aligned?"* — SENTINEL's outbound-only architecture directly satisfies the CI Fortify network isolation mandate. We're happy to walk through the specific clauses.
