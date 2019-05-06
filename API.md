## WBSelector

Indicates mouse hovering document element with graphical interface and animation.

### Constructor

`new WBSelector(selectorElm: HTMLElement, wbSession: WBSession): WBSelector`

Parameter | Description
:- | :-
`selectorElm: HTMLElement` | Selector element to be used in this class.
`wbSession: WBSession` | Session which stores data and status.

Returns | Description
:- | :-
`WBSelector` | 


### Properties

Name | Description
:- | :-
`selectorElm: HTMLElement` | WEBuffet selector element.
`progressBarElm: HTMLElement` | Progress bar element.
`hoverElm: HTMLElement` | Element on mouseover.
`wbSession: WBSession` | WBSession object.
`mouseMoveTimeout: number` | Timeout value of a mouse pointer.
`triggerTimeout: number` | Timeout value until triggers selector.


### Methods

`start(): void`

Starts selector functioning.

`stop(): void`

Stops selector functioning.

`setBoundingRectPos(): void`

Draws selection UI around the hovering element.

`whenScanningCompleted(switchMode: Function): void`

Executes input callback function after progress bar transition ends.

Parameter | Description
:- | :-
`switchMode: Function` | Function which will be executed after selection loading.