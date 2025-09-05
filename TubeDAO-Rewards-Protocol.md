# TubeDAO Earnings Protocol

**Version 1.0** | **Last Updated: January 2025**

## Overview

TubeDAO rewards users for contributing high-quality YouTube behavioral data through a business intelligence-driven scoring system that evaluates the market value of each interaction.

## Core Algorithm

The earnings calculation uses a multi-factor analysis framework:

```
Final Score = Base Value × Depth Multiplier × Market Multiplier × Freshness Multiplier × Breadth Score × Quality Bonus
```

### Calculation Components

1. **Base Value** - Event type classification score
2. **Depth Multiplier** - Engagement quality assessment  
3. **Market Multiplier** - Timing-based demand adjustment
4. **Freshness Multiplier** - Data recency premium
5. **Breadth Score** - Session diversity evaluation
6. **Quality Bonus** - Overall user quality tier

## Data Quality Categories

### Behavioral Data (Base Score: 8)
Direct user behavior insights
- Video watching, ad interactions, subscriptions

### Engagement Data (Base Score: 4)  
Content interaction patterns
- Likes, comments, seeking, video navigation

### Interaction Data (Base Score: 2)
Basic playback controls
- Play, pause, video start/end events

### Passive Data (Base Score: 1)
Background tracking
- Page views, mouse activity, navigation

### Negative Data (Base Score: -1)
Ad avoidance behavior
- Ad skipping reduces profile value

## Depth Multipliers

### Video Engagement Depth

| Duration | Multiplier | 
|----------|------------|
| 15+ minutes | 1.6x |
| 5-15 minutes | 1.3x |
| 30sec-5min | 1.0x |
| <30 seconds | 0.5x |

### Search Query Complexity

| Word Count | Multiplier |
|------------|------------|
| 6+ words | 1.4x |
| 3-5 words | 1.0x |
| 1-2 words | 0.7x |

### Interaction Intensity
Activity level in 5-minute windows:

| Events/5min | Multiplier |
|-------------|------------|
| 20+ events | 1.5x |
| 5-20 events | 1.0x |
| <5 events | 0.6x |

## Market Timing Multipliers

### Time-Based Demand

| Time Period | Multiplier |
|-------------|------------|
| Peak Hours (7-9 AM, 12-2 PM, 6-10 PM) | 1.4x |
| Standard Hours | 1.0x |
| Low Demand (12-6 AM) | 0.6x |

### Weekly Patterns

| Day Type | Multiplier |
|----------|------------|
| Weekdays (Mon-Fri) | 1.2x |
| Weekends (Sat-Sun) | 0.8x |

## Data Freshness Multipliers

| Data Age | Multiplier |
|----------|------------|
| Real-time (<1 hour) | 1.5x |
| Recent (1-24 hours) | 1.2x |
| Current (1-7 days) | 1.0x |
| Stale (1-4 weeks) | 0.7x |
| Outdated (1+ month) | 0.3x |

## Quality Scoring Framework

Overall quality score (0-10) calculated from:
- Engagement Depth (30% weight)
- Market Timing (25% weight)  
- Data Freshness (25% weight)
- Breadth Diversity (20% weight)

### Quality Tiers

| Score Range | Bonus Multiplier |
|-------------|------------------|
| 8.0-10.0 | 1.5x |
| 6.0-7.9 | 1.2x |
| 4.0-5.9 | 1.0x |
| 2.0-3.9 | 0.7x |
| 0.0-1.9 | 0.4x |

## Algorithm Implementation

### Event Value Calculation

```javascript
calculateEventValue(event, allEvents) {
  const baseValue = getBaseValue(event.event_type);
  const depthMultiplier = calculateDepthMultiplier(event, allEvents);
  const marketMultiplier = calculateMarketMultiplier(event);
  const freshnessMultiplier = calculateFreshnessMultiplier(event);
  const breadthScore = calculateBreadthScore(event, allEvents);
  
  const earnings = baseValue * depthMultiplier * marketMultiplier * freshnessMultiplier * breadthScore;
  return Math.max(0, earnings);
}
```

### Depth Multiplier Logic

```javascript
calculateDepthMultiplier(event, allEvents) {
  if (['video_watch', 'video_start', 'video_end'].includes(event.event_type)) {
    const duration = event.duration || 0;
    if (duration > 900) return 1.6;      // Extended: 15+ minutes
    if (duration > 300) return 1.3;      // Long: 5-15 minutes  
    if (duration > 30) return 1.0;       // Medium: 30sec-5min
    return 0.5;                          // Short: <30 seconds
  }
  
  if (event.event_type === 'search') {
    const queryLength = event.query ? event.query.split(' ').length : 1;
    if (queryLength >= 6) return 1.4;    // Complex: 6+ words
    if (queryLength >= 3) return 1.0;    // Moderate: 3-5 words
    return 0.7;                          // Simple: 1-2 words
  }
  
  const recentEvents = getRecentEvents(allEvents, event.timestamp, 300);
  const interactionCount = recentEvents.length;
  if (interactionCount > 20) return 1.5; // Deep: 20+ events/5min
  if (interactionCount > 5) return 1.0;  // Moderate: 5-20 events/5min
  return 0.6;                            // Surface: <5 events/5min
}
```

### Market Timing Logic

```javascript
calculateMarketMultiplier(event) {
  const eventTime = new Date(event.timestamp);
  const hour = eventTime.getHours();
  const dayOfWeek = eventTime.getDay();
  
  let timeMultiplier = 1.0;
  if ((hour >= 7 && hour <= 9) || (hour >= 12 && hour <= 14) || (hour >= 18 && hour <= 22)) {
    timeMultiplier = 1.4; // Peak hours
  } else if (hour >= 0 && hour <= 6) {
    timeMultiplier = 0.6; // Low demand
  }
  
  const dayMultiplier = (dayOfWeek >= 1 && dayOfWeek <= 5) ? 1.2 : 0.8; // Weekday vs Weekend
  
  return timeMultiplier * dayMultiplier;
}
```

### Freshness Calculation

```javascript
calculateFreshnessMultiplier(event) {
  const ageHours = (Date.now() - new Date(event.timestamp).getTime()) / (1000 * 60 * 60);
  
  if (ageHours < 1) return 1.5;    // Real-time
  if (ageHours < 24) return 1.2;   // Recent  
  if (ageHours < 168) return 1.0;  // Current (1 week)
  if (ageHours < 672) return 0.7;  // Stale (4 weeks)
  return 0.3;                      // Outdated
}
```

### Breadth Score Logic

```javascript
calculateBreadthScore(event, allEvents) {
  const recentEvents = getRecentEvents(allEvents, event.timestamp, 3600); // 1 hour window
  const uniqueEventTypes = new Set(recentEvents.map(e => e.event_type));
  const diversityScore = Math.min(uniqueEventTypes.size / 10, 1.0);
  const sessionScore = Math.min(recentEvents.length / 50, 1.0);
  
  return 0.5 + (diversityScore * 0.3) + (sessionScore * 0.2);
}
```

### Overall Quality Assessment

```javascript
calculateQualityScore(depthMultiplier, marketMultiplier, freshnessMultiplier, breadthScore) {
  const depthScore = Math.min(depthMultiplier * 2.5, 3.0);
  const marketScore = Math.min(marketMultiplier * 2.0, 2.5);
  const freshnessScore = Math.min(freshnessMultiplier * 2.0, 2.5);
  const breadthScoreNormalized = breadthScore * 2.0;
  
  return Math.min(depthScore + marketScore + freshnessScore + breadthScoreNormalized, 10);
}
```

## Calculation Examples

### Example 1: Peak Hour Ad Interaction
```
Base Score: 8
Depth: 1.0x | Market: 1.4x | Freshness: 1.5x | Breadth: 1.0x
Final Score: 8 × 1.0 × 1.4 × 1.5 × 1.0 = 16.8 points
```

### Example 2: Extended Video Watch
```
Base Score: 8  
Depth: 1.6x | Market: 1.2x | Freshness: 1.2x | Breadth: 1.2x
Final Score: 8 × 1.6 × 1.2 × 1.2 × 1.2 = 22.1 points
```

### Example 3: Basic Page View
```
Base Score: 1
Depth: 0.6x | Market: 0.6x | Freshness: 1.0x | Breadth: 0.8x  
Final Score: 1 × 0.6 × 0.6 × 1.0 × 0.8 = 0.3 points
```

## Privacy & Control

- Full control over data collection
- Raw data never leaves your device  
- Only behavioral patterns are shared
- Anonymous data processing

## Technical Implementation

### Anti-Gaming Protection
- Behavioral consistency analysis
- Timing pattern validation
- Interaction depth verification
- Artificial activity detection

### Data Categories
Based on advertising industry insights for sustainable reward distribution aligned with actual market value.

## Protocol Updates

This earning protocol evolves based on:
- Community feedback
- Market demand changes  
- Platform algorithm updates
- Data partnership opportunities

---

**Note:** This protocol describes the scoring mechanism for evaluating data quality. Actual reward values depend on market demand, partnerships, and token economics. Scores represent relative value, not guaranteed monetary amounts.