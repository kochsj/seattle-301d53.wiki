# SMACSS - Scalable and Modular Architecture for CSS

CSS, or cascading style sheets, are a style language that adjusts properties of html elements. Using a CSS style sheet you can make your web page look exactly how you would like. 

SMACSS is a guideline for organizing cascading style sheets. It is a published guideline that aims to standardize the organization of css in an application.

Base file is the place that very general styling is located. Styling ALL <p> tags, the entire body, * (everything). "Wherever there is this element, it looks like this."

Layout describes width and centering things. The LAYOUT of the page. Where things go. Holds all the pieces together.

Modules deal with things that "do things". Specific id's and classes. Specific fields or 'cards'. A lot of the time it contains layout, base, and theme styling but it is PACKAGED into one "module". These do things. You could pick up a module and move it to any other webpage and it would work the same way. Like a shopping cart.

Theme file describes a change in NONE of the structure. Colors, fonts, effects. Strictly the theme of the element(s) or the page. 

Media query: @media (min-width/max-width: 960px) {
   THings inside of the media query
}