# Graph Report - wot_map  (2026-12-04)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 334 nodes · 490 edges · 31 communities (21 shown, 10 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `dccca1ea`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30

## God Nodes (most connected - your core abstractions)
1. `render_chunk()` - 15 edges
2. `canopy()` - 8 edges
3. `make_peak()` - 6 edges
4. `route()` - 6 edges
5. `blur()` - 6 edges
6. `grids()` - 5 edges
7. `pull()` - 5 edges
8. `find()` - 5 edges
9. `st()` - 5 edges
10. `h32()` - 5 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (31 total, 10 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.07
Nodes (21): band_basics(), dist_to_segment(), noise1(), ridge(), blur(), C(), dome(), fbm() (+13 more)

### Community 1 - "Community 1"
Cohesion: 0.06
Nodes (5): ed(), find(), ins(), rm(), st()

### Community 2 - "Community 2"
Cohesion: 0.07
Nodes (28): runs-on, steps, concurrency, cancel-in-progress, group, environment, needs, runs-on (+20 more)

### Community 4 - "Community 4"
Cohesion: 0.20
Nodes (17): blur(), C(), h32(), hillshade(), make_peak(), render_chunk(), canopy(), edt_in() (+9 more)

### Community 6 - "Community 6"
Cohesion: 0.42
Nodes (8): B, C, circleWall(), cityBlocks(), hills(), paintBattle(), paintCampaign(), tents()

### Community 7 - "Community 7"
Cohesion: 0.44
Nodes (8): aqueduct(), B, C, camp(), hills(), paintBattle(), paintCampaign(), walledTown()

### Community 9 - "Community 9"
Cohesion: 0.46
Nodes (7): B, C, cityPlan(), foregate(), hills(), paintBattle(), paintCampaign()

### Community 10 - "Community 10"
Cohesion: 0.46
Nodes (7): B, C, hills(), paintBattle(), paintCampaign(), seaAndLand(), town()

### Community 11 - "Community 11"
Cohesion: 0.43
Nodes (7): B, C, hills(), paintBattle(), paintCampaign(), riverBand(), snow()

### Community 12 - "Community 12"
Cohesion: 0.46
Nodes (7): B, C, cityBlocks(), paintBattle(), paintCampaign(), riverBand(), stoneBlob()

### Community 13 - "Community 13"
Cohesion: 0.39
Nodes (7): B, C, hills(), night(), paintBattle(), paintCampaign(), riverBand()

### Community 14 - "Community 14"
Cohesion: 0.38
Nodes (4): buildBattleSVG(), buildCampaignSVG(), campFire(), GROUPS

### Community 15 - "Community 15"
Cohesion: 0.48
Nodes (6): B, C, grass(), hills(), paintBattle(), paintCampaign()

### Community 16 - "Community 16"
Cohesion: 0.29
Nodes (6): BASE, RESC, RESC_IN, SCENES, SH_ALL, SH_CLOSE

### Community 17 - "Community 17"
Cohesion: 0.38
Nodes (4): buildBattleSVG(), buildCampaignSVG(), GROUPS, ship()

### Community 21 - "Community 21"
Cohesion: 0.40
Nodes (4): BASE, CL_ENGAGED, SCENES, SH_ALL

### Community 25 - "Community 25"
Cohesion: 0.50
Nodes (3): AR, GU, SCENES

### Community 26 - "Community 26"
Cohesion: 0.50
Nodes (3): SCENES, SEAN, SEAN_AT

### Community 27 - "Community 27"
Cohesion: 0.50
Nodes (3): AIEL_AT, ALLY, SCENES

### Community 28 - "Community 28"
Cohesion: 0.50
Nodes (3): AIEL_IN, DEF, SCENES

### Community 29 - "Community 29"
Cohesion: 0.50
Nodes (3): SCENES, TK_AT, TK_IN

## Knowledge Gaps
- **10 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.07397959183673469 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.06290471785383904 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.07142857142857142 - nodes in this community are weakly interconnected._
- **Should `Community 3` be split into smaller, more focused modules?**
  _Cohesion score 0.1380952380952381 - nodes in this community are weakly interconnected._