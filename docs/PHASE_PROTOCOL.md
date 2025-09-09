# ScamShield Phase Protocol

## Session Protocol Implementation

### Start Every Turn
1. **Phase Identification**: Confirm current phase (Plan, Build, Test, Market, Maintain)
2. **Granularity Level**: Ask for high-level or low-level guidance

### End Every Turn
- **Checklist**: Actionable items to do now
- **Questions for Perplexity**: Specific items to verify or research

## Phase Definitions

### Plan Phase
**Purpose**: Requirements gathering, architecture design, and specification creation

**Typical Activities**:
- PRD creation and refinement
- Technical architecture design
- User story mapping
- Risk assessment and mitigation planning
- Resource estimation

**Deliverables**:
- Product Requirements Documents (PRDs)
- Technical specifications
- Architecture diagrams
- Risk registers
- Project timelines

**Exit Criteria**:
- All requirements clearly defined with validation methods
- Technical approach validated and documented
- Risks identified with mitigation strategies
- Resource needs estimated and approved

### Build Phase
**Purpose**: Implementation of features and components

**Typical Activities**:
- Code implementation
- Unit test creation
- Integration development
- Performance optimization
- Documentation writing

**Deliverables**:
- Working code modules
- Unit and integration tests
- Performance benchmarks
- Technical documentation
- Code reviews

**Exit Criteria**:
- All code compiles and tests pass
- Performance benchmarks met
- Documentation complete
- Code review approved

### Test Phase
**Purpose**: Quality assurance and validation

**Typical Activities**:
- Manual testing execution
- Automated test suite validation
- Performance testing
- Accessibility testing
- Security testing

**Deliverables**:
- Test execution reports
- Bug reports and fixes
- Performance test results
- Accessibility compliance reports
- Security audit results

**Exit Criteria**:
- All tests passing
- No critical or high-severity bugs
- Performance targets met
- Accessibility compliance verified
- Security audit passed

### Market Phase
**Purpose**: Store preparation and launch activities

**Typical Activities**:
- Store asset creation
- Privacy policy finalization
- Store listing optimization
- Compliance documentation
- Launch preparation

**Deliverables**:
- Store assets (screenshots, icons, graphics)
- Privacy policy and terms
- Store listing copy
- Compliance documentation
- Launch checklist

**Exit Criteria**:
- All store assets created and validated
- Privacy policy published and accessible
- Store listing complete and approved
- Compliance requirements met
- Launch checklist completed

### Maintain Phase
**Purpose**: Post-launch support and iteration

**Typical Activities**:
- Bug fixes and patches
- Performance monitoring
- User feedback analysis
- Feature iteration planning
- Security updates

**Deliverables**:
- Bug fix releases
- Performance reports
- User feedback analysis
- Feature roadmap updates
- Security patches

**Exit Criteria**:
- Critical bugs resolved
- Performance maintained
- User feedback addressed
- Security vulnerabilities patched
- Next iteration planned

## Granularity Levels

### High-Level Guidance
- Strategic direction and priorities
- Architecture decisions
- Resource allocation
- Risk management
- Timeline planning

### Low-Level Guidance
- Specific implementation details
- Code review and optimization
- Test case creation
- Bug investigation and fixes
- Performance tuning

## Session Flow Examples

### Example 1: Planning Session
```
User: "I need to implement the scene renderer for training scenarios"

Assistant: 
1. Phase? → Plan
2. High-level or low-level guidance? → High-level

[Planning activities...]

Checklist:
- [ ] Create detailed PRD for scene renderer
- [ ] Define JSON schema for scenario content
- [ ] Identify performance requirements
- [ ] Plan accessibility compliance approach

Questions for Perplexity:
- What are the latest Flutter accessibility best practices?
- What are the current WCAG 2.1 AA requirements for mobile apps?
```

### Example 2: Building Session
```
User: "Implement the scene renderer widget"

Assistant:
1. Phase? → Build
2. High-level or low-level guidance? → Low-level

[Implementation activities...]

Checklist:
- [ ] Create SceneRenderer widget with proper semantics
- [ ] Implement indicator preservation logic
- [ ] Add unit tests for rendering accuracy
- [ ] Create performance benchmarks

Questions for Perplexity:
- What are the Flutter performance profiling best practices?
- How to implement proper semantic labels for screen readers?
```

## Quality Gates

### Phase Transition Criteria
- **Plan → Build**: All requirements defined, architecture approved, resources allocated
- **Build → Test**: Code complete, unit tests passing, documentation ready
- **Test → Market**: All tests passing, performance validated, compliance verified
- **Market → Maintain**: Launch successful, monitoring in place, feedback channels active

### Continuous Validation
- Privacy compliance maintained throughout all phases
- Accessibility requirements validated in each phase
- Performance benchmarks monitored continuously
- Security considerations reviewed in each phase

## Risk Management

### Phase-Specific Risks
- **Plan**: Requirements ambiguity, scope creep, resource constraints
- **Build**: Technical complexity, performance issues, integration problems
- **Test**: Quality gaps, compliance failures, timeline delays
- **Market**: Store rejection, compliance issues, launch problems
- **Maintain**: Bug discovery, performance degradation, security vulnerabilities

### Mitigation Strategies
- Regular phase reviews and checkpoints
- Continuous stakeholder communication
- Proactive risk identification and planning
- Contingency planning for critical risks
- Early warning systems for quality issues
