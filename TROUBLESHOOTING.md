# Troubleshooting and FAQ

## Toroid Winding

Winding the toroids correctly is critical for getting the most out of your Pebble HF and for protecting your finals (RF transmitting transistors).

The Pebble HF uses a **Class E PA design**. This high-efficiency design is what allows the Pebble HF to operate without a heatsink. However, this efficiency depends on well-wound toroids.

### Winding Tips

- **Pull each turn tight** — loose windings reduce efficiency
- **Space turns evenly** — consistent spacing improves performance
- **Inspect your work** — poor windings are the most common cause of issues

### Expected Performance

With proper toroid winding and 13.8V input:

| Efficiency | Output Power | Notes |
|------------|--------------|-------|
| 75–79% | 4.5–5.5 W | Normal, healthy operation |
| Below 50% | Reduced | Excessive heat generated |

> **Warning:** If efficiency drops below 50%, the PA will generate considerable heat. This will eventually cause the BS170 transistors to fail after extended TX periods.

### Protection

The Pebble HF includes diode protection against poor SWR and accidental transmission with no antenna connected. **The most likely cause of failed transistors is improper toroid winding**, not SWR issues.

---

## Frequently Asked Questions

### Q: What is the setup for digital modes?

For digital modes (FT8, JS8Call, etc.), you will need an external USB sound card.

#### Connections

| Sound Card Jack | Connects To |
|-----------------|-------------|
| Input (red) | Pebble HF headphone output |
| Output (green) | Pebble HF mic/key input |

#### Recommended Settings

1. **Firmware**: Use v1.0.4 or later (fixes sound card compatibility issues)
2. **VOX**: Set to **ON**
3. **Noise Gate**: Set to **50** (increase if you experience unexpected TX)
4. **Practice Mode**: Start with **ON** to verify timing before transmitting

#### Setup Procedure

1. Connect the sound card as shown above
2. Set **Practice Mode** to **ON**
3. Configure your digital mode software (WSJT-X, JS8Call, etc.) to use VOX for the radio
4. Verify the radio keys at the correct times
5. Set **Practice Mode** to **OFF** to transmit for real

#### Sound Card Compatibility Note

Starting with firmware v1.0.4, when VOX mode is enabled, the Tip conductor from the TRS (tip-ring-sleeve) audio cable is ignored. Some sound cards have impedance characteristics that would cause the radio to transmit as if the PTT button was pressed. This change improves compatibility with a wider range of external sound cards.

---

### Q: What headphones or speaker should I use? (My audio is too quiet)

**Best choice: headphones rated 300–2,000 ohms (Ω) per side, or a powered speaker.**

| Headphone / Speaker Type | Typical Impedance | Volume on the Pebble HF |
|--------------------------|-------------------|-------------------------|
| Powered (amplified) speaker | High (10 kΩ+ input) | Loud — works great |
| High-impedance headphones | 300–2,000 Ω | Good — recommended |
| Studio headphones | 80–250 Ω | Somewhat quiet |
| Phone earbuds, gaming and many "hi-fi" headphones | 16–32 Ω | Too quiet |

The impedance is usually printed on the box, in the specs, or on the headphone cable. You can also measure it with a multimeter set to ohms, between the plug's tip and sleeve.

#### Why Some Headphones Are Quieter

The Pebble HF has no separate headphone amplifier. To keep the design simple and power use low, the audio comes straight from the processor through a resistor of about 300 Ω. That works well with headphones whose impedance is similar to or higher than that resistor.

Low-impedance headphones (16–32 Ω) are designed for phones and amplifiers that can supply a lot of current. On the Pebble HF, most of the audio signal is lost in that resistor before it reaches the headphones, so they can be 10–20 times quieter than high-impedance headphones. Expensive headphones are often low-impedance, so a "better" pair can sound worse here.

Powered speakers work well because they have their own amplifier and only need a small signal from the radio.

#### Check Your Plug

| Plug Type | Contacts | Result |
|-----------|----------|--------|
| Standard stereo (2 black rings) | 3 | **Recommended** — both sides get the same audio |
| Phone headset with built-in mic (3 black rings) | 4 | Connects incorrectly — very quiet or silent, whatever the impedance |
| Mono (1 black ring) | 2 | Shorts out the audio — nearly silent |

> **Tip:** If you only have a mono plug, use a mono-to-stereo adapter or a cable with a stereo plug.

---

### Q: My display shows only a row of light black boxes on the top line. Is my board dead?

Almost certainly not. This is one of the most common things to see on a newly built kit, and it usually has a simple fix.

#### What It Means

The boxes show that the LCD is getting power and its contrast is set. What's missing is the data: the microcontroller isn't getting its messages through to the display, so the LCD has nothing to show. The rest of the radio may be working perfectly, but if it can't talk to the LCD, this is all you will see.

It is rarely a firmware problem or a faulty part. The most common cause is a solder joint on the LCD connections that isn't making a good electrical connection. Even experienced builders run into this, and a joint can look fine at a glance and still not connect.

#### How to Fix It

1. **Disconnect power** before you start working on the board.
2. **Inspect every LCD solder joint** under good light, ideally with a magnifier. Check both places where the LCD connection is soldered: on the LCD module and on the main board.
3. **Look for these signs of a poor joint:**
   - Dull, grainy or lumpy solder (a "cold" joint)
   - Solder that sits on the pad but doesn't flow up the pin, or the other way round
   - A visible gap or ring around the pin
   - A pin with too little solder, or none at all
   - Solder bridging two neighboring pins
4. **Reflow any doubtful joints.** Hold the iron so it heats the pad and the pin together for a second or two, then feed in a little fresh solder. It should flow smoothly and form a shiny, volcano-shaped fillet around the pin. If you aren't sure which joints are bad, it does no harm to reflow them all.
5. **Power up again** and check the display.

> **Tip:** If you're new to soldering, search online for "cold solder joint" pictures and short soldering technique videos. Seeing good and bad joints side by side makes them much easier to spot on your own board.

If you've reflowed all the LCD joints and still see only boxes, check the solder joints around the microcontroller next, then ask for help on the Discord channel (see below).

---

### Q: How can I check my soldering on the toroids?

The toroids are the most common source of trouble on a new build, so they are a good place to start if your radio doesn't receive, receives only weakly, or puts out little or no power. Both toroids are in the receive path and the transmit path, so a poor connection on either one affects both.

#### Why Toroid Joints Fail

The toroid wire is coated with a thin layer of enamel insulation. Solder won't stick to the enamel, so if any is left where the wire goes into the board, the joint can look soldered but make little or no electrical contact. This is easy to miss, and it is the most common toroid problem we see.

#### Check With a Multimeter

You can test each toroid without removing anything. Instead of probing the toroid wires themselves, you measure between two nearby capacitor pads that are connected through the toroid. This tests the toroid's solder joints along with the winding.

1. **Disconnect power** from the radio.
2. Set your multimeter to **continuity** (beep) mode, or to its lowest **resistance (Ω)** range.
3. Hold the board with the antenna jack (**J4**) at the top right. The two toroids are just to the left of and below it, above the long row of header pins:
   - **LX1** is the toroid on the left, marked *T37-2/9T* on the board.
   - **LX2** is the toroid on the right, next to the antenna jack, marked *T37-2/7T*.
4. Find these small capacitors near the toroids. Each one has two solder pads.
   - **CX1** sits above LX1, in a horizontal row of small capacitors. Its pads are side by side (left and right).
   - **CX2** sits between LX1 and LX2. Its pads are one above the other (top and bottom).
   - **CX4** sits just to the left of LX2. Its pads are one above the other (top and bottom).
5. Take these measurements:

| Toroid | Measure Between | Good Result |
|--------|-----------------|-------------|
| LX1 | Right pad of CX1 and bottom pad of CX2 | Beeps, or reads close to 0 Ω |
| LX2 | Top pad of CX2 and top pad of CX4 | Beeps, or reads close to 0 Ω |

If a toroid passes, its solder joints are very likely fine. If it doesn't beep, or reads more than a few ohms or open circuit, at least one of that toroid's solder joints isn't making good contact.

> **Tip:** Press the probes down firmly on the pads, and touch the probe tips together first to see what "0" looks like on your meter.

#### How to Fix a Bad Toroid Joint

Reflowing the existing joint usually won't help, because the enamel is still under the solder. The reliable fix is:

1. Desolder and remove the toroid.
2. Scrape the enamel off both wire ends with a hobby knife or fine sandpaper until the copper is bright all the way around, right up to where the wire will enter the board.
3. Tin the bare ends with a little solder. The solder should flow onto the wire easily; if it beads up, there's still enamel left.
4. Fit the toroid again and solder it, making sure the solder flows onto the wire and the pad.
5. Repeat the continuity check above.

If you'd like a second opinion, you're welcome to post clear, close-up photos of your toroids on the Discord channel (see below).

---

### Q: How do I report issues?

For community support, please join the **Discord channel** listed on the quickstart guide that came with your Pebble HF.
