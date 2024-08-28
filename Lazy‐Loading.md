# Lazy Loading
Lazy loading in Angular is a technique used to improve the performance of large applications by loading feature modules only when they are needed. Instead of loading the entire application at once, which can increase initial load time, Angular allows you to break down your app into smaller modules and load them on demand.

# How Lazy Loading Works:

In Angular, lazy loading is typically implemented with the router. When a user navigates to a route that requires a specific module, Angular loads that module dynamically.