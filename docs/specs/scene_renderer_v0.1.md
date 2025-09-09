# Scene Renderer v0.1 Specification

## Overview

The Scene Renderer is responsible for displaying training scenarios with exact indicator preservation, supporting both youth and adult audiences through dual-audience outputs. It renders scam scenarios with precise formatting, maintains accessibility compliance, and provides offline-first operation.

## Requirements

### MUST Requirements
- **MUST** preserve exact scam indicators (amounts, URLs, phone numbers, formatting)
  - *Validation*: Automated tests with golden cases for each indicator type
- **MUST** support dual-audience rendering (youth + adult content variants)
  - *Validation*: Content switching tests and audience-specific validation
- **MUST** operate completely offline with no network dependencies
  - *Validation*: Network isolation tests and dependency audit
- **MUST** maintain accessibility compliance (WCAG 2.1 AA)
  - *Validation*: Automated accessibility tests and screen reader validation
- **MUST** render scenarios from bundled JSON content
  - *Validation*: JSON schema validation and content loading tests

### SHOULD Requirements
- **SHOULD** support smooth animations and transitions
  - *Validation*: Performance benchmarks and animation smoothness tests
- **SHOULD** optimize for memory usage (<100MB during gameplay)
  - *Validation*: Memory profiling and leak detection tests
- **SHOULD** support dark mode and high contrast themes
  - *Validation*: Theme switching tests and visual validation

## Design & Alternatives

### Primary Design: Flutter Widget Tree
```
SceneRenderer
├── ScenarioHeader (title, category, difficulty)
├── ContentArea
│   ├── MessageBubble (scam text with exact formatting)
│   ├── ContextPanel (sender info, timestamp)
│   └── InteractionZone (user choices, feedback)
└── NavigationControls (next, back, skip)
```

### Alternative Approaches Considered
1. **WebView-based rendering**: Rejected due to offline requirements and performance concerns
2. **Custom painting**: Rejected due to accessibility limitations and development complexity
3. **Native platform views**: Rejected due to cross-platform consistency requirements

### Technical Stack
- **Framework**: Flutter/Dart
- **State Management**: Provider pattern for scenario state
- **Content Format**: JSON with schema validation
- **Accessibility**: Semantics widgets and screen reader support

## Tests & Golden Cases

### Indicator Preservation Tests
```dart
// Golden test cases for exact indicator preservation
final goldenCases = [
  {
    'input': 'You won $1,998.88! Click wa.me/1234567890',
    'expected': 'You won $1,998.88! Click wa.me/1234567890',
    'type': 'amount_url'
  },
  {
    'input': 'VOID 2000 - Urgent payment required',
    'expected': 'VOID 2000 - Urgent payment required',
    'type': 'void_check'
  },
  {
    'input': 'Earn £300–800/day working from home',
    'expected': 'Earn £300–800/day working from home',
    'type': 'income_range'
  }
];
```

### Accessibility Tests
- Screen reader navigation flow
- High contrast mode rendering
- Large text scaling (up to 200%)
- Keyboard navigation support
- Focus management

### Performance Tests
- Rendering time <100ms for typical scenarios
- Memory usage <50MB for active scenario
- Smooth 60fps animations
- No memory leaks during scenario transitions

## Audit/Logging

### Compliance Tracking
- Content source validation (scenario ID, version, category)
- Rendering accuracy verification (indicator preservation)
- Accessibility compliance checks
- Performance benchmark recording

### Audit Trail
- Scenario rendering events (timestamp, scenario ID, audience type)
- User interaction logging (choices made, time spent)
- Error tracking (rendering failures, content issues)
- Performance metrics (render time, memory usage)

## Risks & Mitigations

### High-Risk Areas
1. **Indicator Corruption**: Risk of modifying scam indicators during rendering
   - *Mitigation*: Immutable content handling and automated golden case testing
2. **Accessibility Failures**: Risk of breaking screen reader compatibility
   - *Mitigation*: Comprehensive accessibility testing and semantic markup
3. **Performance Degradation**: Risk of slow rendering on older devices
   - *Mitigation*: Performance profiling and optimization for target devices

### Medium-Risk Areas
1. **Content Loading Failures**: Risk of JSON parsing or schema validation errors
   - *Mitigation*: Robust error handling and fallback content
2. **Memory Leaks**: Risk of accumulating memory during extended use
   - *Mitigation*: Memory profiling and proper widget disposal

## Exec Guarantees

### Delivery Commitments
- **Week 1**: Core rendering engine with basic scenario support
- **Week 2**: Dual-audience content switching and accessibility features
- **Week 3**: Performance optimization and comprehensive testing
- **Week 4**: Integration testing and documentation completion

### Quality Guarantees
- 100% test coverage for indicator preservation
- WCAG 2.1 AA compliance verification
- Performance benchmarks met on target devices
- Zero network dependencies

## Practitioner Rules

### Development Guidelines
1. **Content Handling**: Never modify scam indicators during rendering
2. **Accessibility**: Always include semantic labels and screen reader support
3. **Performance**: Profile memory usage and rendering performance regularly
4. **Testing**: Run golden case tests before any content changes

### Maintenance Procedures
1. **Content Updates**: Validate against schema before deployment
2. **Performance Monitoring**: Regular profiling on target devices
3. **Accessibility Audits**: Quarterly compliance verification
4. **Security Reviews**: Annual review of content handling security

## Appendix

### Benchmarks
- **Target Devices**: Android 21+, iOS 12+
- **Performance**: <100ms render time, <50MB memory usage
- **Accessibility**: WCAG 2.1 AA compliance
- **Content**: Support for 100+ scenarios with dual-audience variants

### Citations
- Flutter Accessibility Guidelines: https://docs.flutter.dev/development/accessibility-and-localization/accessibility
- WCAG 2.1 AA Standards: https://www.w3.org/WAI/WCAG21/quickref/
- ScamShield Content Schema: `/docs/content/schema.json`

### Integration Checklist
- [ ] JSON content schema validation
- [ ] Provider state management integration
- [ ] Accessibility testing framework setup
- [ ] Performance monitoring integration
- [ ] Error handling and logging setup
- [ ] Documentation and code comments complete
