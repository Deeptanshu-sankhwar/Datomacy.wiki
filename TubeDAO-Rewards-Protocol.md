> **Version 1.0** | **Last Updated: 5th September 2025**

## Table of Contents

- [Overview](#overview)
- [Core Algorithm](#core-algorithm)
- [Data Quality Categories](#data-quality-categories)
- [Depth Multipliers](#depth-multipliers)
- [Market Timing Multipliers](#market-timing-multipliers)
- [Data Freshness Multipliers](#data-freshness-multipliers)
- [Quality Scoring Framework](#quality-scoring-framework)
- [Algorithm Implementation](#algorithm-implementation)
- [Calculation Examples](#calculation-examples)
- [Privacy & Control](#privacy--control)
- [Technical Implementation](#technical-implementation)
- [Protocol Updates](#protocol-updates)

## Overview

TubeDAO rewards users for contributing high-quality YouTube behavioral data through a business intelligence-driven scoring system that evaluates the market value of each interaction.

## Core Algorithm

The earnings calculation uses a **multi-factor analysis framework**:

```
Final Score = Base Value × Depth Multiplier × Market Multiplier × Freshness Multiplier × Breadth Score × Quality Bonus
```

### Calculation Components

| Component | Description |
|-----------|-------------|
| **Base Value** | Event type classification score |
| **Depth Multiplier** | Engagement quality assessment |
| **Market Multiplier** | Timing-based demand adjustment |
| **Freshness Multiplier** | Data recency premium |
| **Breadth Score** | Session diversity evaluation |
| **Quality Bonus** | Overall user quality tier |

## Data Quality Categories

| Category | Base Score | Description | Examples |
|----------|------------|-------------|----------|
| **Behavioral Data** | 8 | Direct user behavior insights | Video watching, subscriptions, channel interactions |
| **Ad Behavior Data** | 6 | Ad interaction patterns | Ad skipping, ad completion, ad clicks |
| **Engagement Data** | 4 | Content interaction patterns | Likes, comments, seeking, video navigation |
| **Interaction Data** | 2 | Basic playback controls | Play, pause, video start/end events |
| **Passive Data** | 1 | Background tracking | Page views, mouse activity, navigation |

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

| Component | Weight | Description |
|-----------|--------|-------------|
| **Engagement Depth** | 30% | How meaningful the interaction was |
| **Market Timing** | 25% | When the interaction occurred |
| **Data Freshness** | 25% | How recent the data is |
| **Breadth Diversity** | 20% | Variety of interactions in session |

### Quality Tiers

| Score Range | Bonus Multiplier | Tier |
|-------------|------------------|------|
| 8.0-10.0 | 1.5x | Excellent |
| 6.0-7.9 | 1.2x | Good |
| 4.0-5.9 | 1.0x | Average |
| 2.0-3.9 | 0.7x | Poor |
| 0.0-1.9 | 0.4x | Very Poor |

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

| Example | Base Score | Depth | Market | Freshness | Breadth | Final Score |
|---------|------------|-------|--------|-----------|---------|-------------|
| **Peak Hour Ad Interaction** | 8 | 1.0x | 1.4x | 1.5x | 1.0x | **16.8 points** |
| **Extended Video Watch** | 8 | 1.6x | 1.2x | 1.2x | 1.2x | **22.1 points** |
| **Basic Page View** | 1 | 0.6x | 0.6x | 1.0x | 0.8x | **0.3 points** |

### Detailed Breakdown

#### Example 1: Peak Hour Ad Interaction
```
8 × 1.0 × 1.4 × 1.5 × 1.0 = 16.8 points
```

#### Example 2: Extended Video Watch  
```
8 × 1.6 × 1.2 × 1.2 × 1.2 = 22.1 points
```

#### Example 3: Basic Page View
```
1 × 0.6 × 0.6 × 1.0 × 0.8 = 0.3 points
```

## Privacy & Control

| Feature | Description |
|---------|-------------|
| **User Control** | Full control over data collection |
| **Data Privacy** | Raw data never leaves your device |
| **Sharing Model** | Only behavioral patterns are shared |
| **Processing** | Anonymous data processing |

## Technical Implementation

### Anti-Gaming Protection

| Protection | Method |
|------------|--------|
| **Behavioral Analysis** | Consistency pattern validation |
| **Timing Validation** | Natural interaction timing checks |
| **Depth Verification** | Meaningful engagement verification |
| **Activity Detection** | Artificial behavior identification |

### Data Categories Foundation

Based on advertising industry insights for sustainable reward distribution aligned with actual market value.

## Protocol Updates

This earning protocol evolves based on:

- **Community feedback** - User suggestions and improvements
- **Market demand changes** - Advertiser value adjustments  
- **Platform algorithm updates** - YouTube platform changes
- **Data partnership opportunities** - New data monetization channels

---

> **Important Note:** This protocol describes the scoring mechanism for evaluating data quality. Actual reward values depend on market demand, partnerships, and token economics. Scores represent relative value, not guaranteed monetary amounts.
