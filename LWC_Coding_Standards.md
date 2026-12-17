
# LWC Coding Standards
- Use clear, descriptive names for components, properties, and handlers.
- Keep components small and focused on one responsibility.
- Prefer Lightning Data Service and `@wire` for Salesforce data access.
- Validate and sanitize user-provided or external data.
- Do not expose secrets, tokens, or sensitive information in client-side code.
- Use SLDS and semantic HTML to maintain consistent, accessible UI.
- Support keyboard navigation, visible focus, and meaningful labels.
- Avoid direct DOM manipulation unless required; use template bindings instead.
- Handle asynchronous errors and display safe, user-friendly messages.
- Remove event listeners, timers, and subscriptions when components are destroyed.
- Keep JavaScript logic testable and avoid unnecessary shared state.