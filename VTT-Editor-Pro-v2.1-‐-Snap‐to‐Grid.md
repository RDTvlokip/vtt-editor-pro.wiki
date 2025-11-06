# 📏 VTT Editor Pro v2.1 - Snap-to-Grid

Complete guide to the Snap-to-Grid feature in VTT Editor Pro v2.1.

---

## 📖 What is Snap-to-Grid?

Snap-to-Grid is a feature that **automatically aligns cue timestamps** to a time grid. When you resize or move a region, the start and end times "snap" to the nearest grid interval.

### Why Use It?

**Without Snap-to-Grid**:
```
Cue 1: 00:00:05.387 --> 00:00:07.923
Cue 2: 00:00:08.156 --> 00:00:10.441
Cue 3: 00:00:11.072 --> 00:00:13.889
```
Irregular, hard to manage, inconsistent.

**With Snap-to-Grid (250ms)**:
```
Cue 1: 00:00:05.250 --> 00:00:08.000
Cue 2: 00:00:08.250 --> 00:00:10.500
Cue 3: 00:00:11.000 --> 00:00:14.000
```
Clean, consistent, professional!

---

## 🚀 How to Use

### Step 1: Enable Snap-to-Grid

1. Locate the **"🧲 Snap Grid"** checkbox in the top bar
2. Click to enable
3. A toast notification confirms: "Snap Grid activated (100ms)"

### Step 2: Choose Interval

1. Click the **dropdown** next to "Snap Grid"
2. Select interval:
   - 10ms
   - 50ms
   - **100ms** (default)
   - 250ms
   - 500ms
   - 1s

3. Toast updates: "Snap Grid updated (250ms)"

### Step 3: Resize Regions

1. **Drag** a region's resize handle (left or right edge)
2. As you drag, the handle moves freely
3. **When you release**, the timestamp snaps to the nearest grid point
4. The cue updates with the snapped value

---

## 🎯 How It Works

### Algorithm

The snap algorithm is simple:

```javascript
function snapToGrid(value) {
    if (!snapEnabled) return value;
    return Math.round(value / snapInterval) * snapInterval;
}
```

### Example Calculations

**Interval: 250ms (0.25s)**

| Original Value | Calculation | Snapped Value |
|----------------|-------------|---------------|
| 5.387s | `round(5.387/0.25)*0.25` | **5.375s** |
| 7.923s | `round(7.923/0.25)*0.25` | **8.000s** |
| 10.156s | `round(10.156/0.25)*0.25` | **10.250s** |

**Interval: 100ms (0.1s)**

| Original Value | Calculation | Snapped Value |
|----------------|-------------|---------------|
| 5.387s | `round(5.387/0.1)*0.1` | **5.400s** |
| 7.923s | `round(7.923/0.1)*0.1` | **7.900s** |
| 10.156s | `round(10.156/0.1)*0.1` | **10.200s** |

---

## 🎛️ Interval Guide

### 10ms - Ultra Precise

**Use case**: Extremely precise dialogue timing

- **Interval**: 0.01s
- **Grid points**: 0.00, 0.01, 0.02, 0.03...
- **Precision**: Very high
- **When to use**: Professional video subtitles, fast speech

**Example**:
```
Original: 5.387s → Snapped: 5.390s
Original: 5.394s → Snapped: 5.390s
Original: 5.396s → Snapped: 5.400s
```

---

### 50ms - High Precision

**Use case**: Accurate dialogue, audiobooks

- **Interval**: 0.05s
- **Grid points**: 0.00, 0.05, 0.10, 0.15, 0.20...
- **Precision**: High
- **When to use**: Podcasts, interviews, dialogue-heavy content

**Example**:
```
Original: 5.387s → Snapped: 5.400s
Original: 5.412s → Snapped: 5.400s
Original: 5.438s → Snapped: 5.450s
```

---

### 100ms - Balanced (Default)

**Use case**: General subtitles, most common

- **Interval**: 0.1s
- **Grid points**: 0.0, 0.1, 0.2, 0.3, 0.4...
- **Precision**: Moderate
- **When to use**: Movies, TV shows, general content

**Example**:
```
Original: 5.387s → Snapped: 5.400s
Original: 5.412s → Snapped: 5.400s
Original: 5.451s → Snapped: 5.500s
```

**Best all-around choice!**

---

### 250ms - Fast Workflow

**Use case**: Karaoke, song lyrics, quick timing

- **Interval**: 0.25s (quarter second)
- **Grid points**: 0.00, 0.25, 0.50, 0.75, 1.00...
- **Precision**: Low-moderate
- **When to use**: Music videos, karaoke, singing

**Example**:
```
Original: 5.387s → Snapped: 5.500s
Original: 5.412s → Snapped: 5.500s
Original: 5.651s → Snapped: 5.750s
```

---

### 500ms - Half-Second

**Use case**: Loose timing, presentations

- **Interval**: 0.5s (half second)
- **Grid points**: 0.0, 0.5, 1.0, 1.5, 2.0...
- **Precision**: Low
- **When to use**: Presentations, chapter markers

**Example**:
```
Original: 5.387s → Snapped: 5.500s
Original: 5.712s → Snapped: 5.500s
Original: 5.751s → Snapped: 6.000s
```

---

### 1000ms (1s) - Full Second

**Use case**: Rough timing, chapter markers

- **Interval**: 1.0s (full second)
- **Grid points**: 0, 1, 2, 3, 4, 5...
- **Precision**: Very low
- **When to use**: Chapter divisions, rough drafts

**Example**:
```
Original: 5.387s → Snapped: 5.000s
Original: 5.512s → Snapped: 6.000s
Original: 7.923s → Snapped: 8.000s
```

---

## 🎨 Visual Feedback

### Resize Tooltip (v2.1)

When resizing with Snap-to-Grid enabled:

1. **While dragging**: Tooltip shows precise un-snapped value
   - Example: `00:00:05.387`

2. **When released**: Value snaps instantly
   - Example: `00:00:05.375` (with 250ms interval)

3. **Tooltip disappears**: Confirms snap completed

### No Visual Grid Lines

**Note**: VTT Editor Pro does NOT display grid lines on the waveform. The grid is virtual and only applies when resizing.

**Why?** To keep the waveform clean and uncluttered.

---

## 💡 Best Practices

### When to Enable Snap-to-Grid

✅ **Enable when**:
- Creating new cues from scratch
- Timing music/karaoke
- Want consistent, professional timing
- Working quickly

❌ **Disable when**:
- Fine-tuning existing cues
- Precise dialogue timing required
- Original timestamps must be preserved
- Working with pre-timed content

---

### Recommended Intervals by Content Type

| Content Type | Recommended Interval | Reason |
|--------------|---------------------|--------|
| **Movie subtitles** | 100ms | Balance precision/speed |
| **TV shows** | 100ms | Standard industry practice |
| **Karaoke** | 250ms or 500ms | Music timing less precise |
| **Podcasts** | 100ms or 250ms | Speech is less critical |
| **Audiobooks** | 100ms | Dialogue needs precision |
| **Music videos** | 250ms | Aligned with beats |
| **Chapter markers** | 1000ms | Rough divisions |
| **Presentations** | 500ms or 1000ms | Loose timing |

---

## 🔄 Workflow Examples

### Example 1: Creating Karaoke Subtitles

**Goal**: Time 50 lines of song lyrics

1. **Enable Snap Grid**: Check "🧲 Snap Grid"
2. **Set interval**: 250ms (good for music)
3. **Play audio**: Press `Space`
4. **Mark beats**: Use `Ctrl+S` and `Ctrl+E` on the beat
5. **Add text**: Type lyrics
6. **Save**: Press `Ctrl+Enter`
7. **Repeat**: All timestamps auto-align to 250ms grid

**Time saved**: ~30% faster than manual precision

---

### Example 2: Fine-Tuning Movie Subtitles

**Goal**: Adjust timing of pre-imported subtitles

1. **Disable Snap Grid**: Uncheck "🧲 Snap Grid"
2. **Import VTT**: Load existing subtitle file
3. **Fine-tune**: Drag handles to precise positions
4. **No snapping**: Timestamps stay exactly where you place them

**Precision**: Maximum control

---

### Example 3: Mixed Workflow

**Goal**: Create rough timing, then refine

**Phase 1: Rough Timing**
1. **Enable Snap Grid** (250ms)
2. Quickly create 100 cues
3. Timestamps auto-align

**Phase 2: Refinement**
1. **Disable Snap Grid**
2. Fine-tune 10 critical cues
3. Precise control

**Best of both worlds!**

---

## ⚙️ Technical Details

### When Snap Occurs

Snap-to-Grid applies:
- ✅ When **releasing** resize handle (update-end event)
- ✅ After **manual drag** completes
- ❌ NOT during drag (fluid movement)
- ❌ NOT when typing timestamps manually

### Manual Timestamps

If you type timestamps manually in the form fields:
```
Start: 5.387
End: 7.923
```

These values are **NOT snapped** when saved.

**Snap only applies to visual drag/resize on waveform.**

---

### Snap + Overlap Prevention

Snap-to-Grid works with overlap prevention:

1. Timestamp snaps to grid
2. Overlap detection runs
3. If overlap, cue adjusts to avoid it
4. Snap has lower priority than overlap prevention

**Example**:
```
Cue 1 ends: 5.250s
Cue 2 start: 5.387s

With snap (250ms): Would snap to 5.250s
But: Overlap detected!
Result: Snaps to 5.251s (slightly after Cue 1)
```

---

## 🚫 Limitations

### Cannot Snap Existing Cues

Enabling Snap-to-Grid does **NOT** retroactively snap existing cues.

**To snap all existing cues**:
1. Enable Snap Grid
2. Manually drag each region slightly
3. Release (triggers snap)

**No bulk snap operation exists** (yet).

---

### Cannot Customize Intervals

Only 6 intervals available:
- 10ms, 50ms, 100ms, 250ms, 500ms, 1000ms

**Cannot set custom values** like 75ms or 333ms.

---

### No Grid Visualization

No visual grid lines on waveform (by design).

**Workaround**: Use zoom and eye measurement.

---

## 🎯 Pro Tips

### Tip 1: Toggle Snap On-the-Fly

Enable/disable snap while working:
- Snap ON for quick cues
- Snap OFF for precise adjustment
- Toggle between modes frequently

### Tip 2: Combine with Zoom

1. Zoom in for precise view
2. Enable snap (100ms)
3. Adjust cues
4. Zoom out to see big picture

### Tip 3: Start Coarse, End Fine

1. Use **500ms** snap for initial rough timing
2. Switch to **100ms** for refinement
3. Disable snap for final precision touches

### Tip 4: Consistent Intervals

Stick to **one interval** per project for consistency:
- All cues align to same grid
- Professional, uniform appearance

### Tip 5: Karaoke Workflow

For music:
1. Set interval to **250ms** or **500ms**
2. Tap along to beat
3. Mark cues on beat
4. Timestamps auto-align to rhythm

---

## 📊 Comparison Table

| Interval | Precision | Speed | Best For |
|----------|-----------|-------|----------|
| **10ms** | ⭐⭐⭐⭐⭐ | ⭐ | Ultra-precise dialogue |
| **50ms** | ⭐⭐⭐⭐ | ⭐⭐ | Audiobooks, podcasts |
| **100ms** | ⭐⭐⭐ | ⭐⭐⭐ | **General use (BEST)** |
| **250ms** | ⭐⭐ | ⭐⭐⭐⭐ | Karaoke, music |
| **500ms** | ⭐ | ⭐⭐⭐⭐⭐ | Quick drafts |
| **1000ms** | ⭐ | ⭐⭐⭐⭐⭐ | Chapters |

---

## 📚 See Also

- [Features](https://github.com/RDTvlokip/vtt-editor-pro/wiki/VTT-Editor-Pro-v2.1-%E2%80%90-Features) - All features overview
- [Usage Guide](https://github.com/RDTvlokip/vtt-editor-pro/wiki/VTT-Editor-Pro-v2.1-%E2%80%90-Usage-Guide) - General usage
- [Batch Editing](https://github.com/RDTvlokip/vtt-editor-pro/wiki/VTT-Editor-Pro-v2.1-%E2%80%90-Batch-Text-Editing) - Mass text editing
- [Home](https://github.com/RDTvlokip/vtt-editor-pro/wiki) - Documentation home

---

[← Back to home](https://github.com/RDTvlokip/vtt-editor-pro/wiki) | [Features →](https://github.com/RDTvlokip/vtt-editor-pro/wiki/VTT-Editor-Pro-v2.1-%E2%80%90-Features)