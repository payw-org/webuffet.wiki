* [WBSelector](#WBSelector)
* [EventCollector](#EventCollector)

---

# WBSelector

Indicates mouse hovering document element with graphical interface and animation.

## Constructor

### new WBSelector(selectorElm: HTMLElement, wbSession: WBSession): WBSelector

Parameter | Description
:- | :-
selectorElm: HTMLElement | Selector element to be used in this class.
wbSession: WBSession | Session which stores data and status.

Returns | Description
:- | :-
WBSelector | 


## Properties

Name | Description
:- | :-
selectorElm: HTMLElement | WEBuffet selector element.
progressBarElm: HTMLElement | Progress bar element.
hoverElm: HTMLElement | Element on mouseover.
wbSession: WBSession | WBSession object.
mouseMoveTimeout: number | Timeout value of a mouse pointer.
triggerTimeout: number | Timeout value until triggers selector.


## Methods

### start(): void

> Starts selector functioning.

### stop(): void

> Stops selector functioning.

### setBoundingRectPos(): void

> Draws selection UI around the hovering element.

### whenScanningCompleted(switchMode: Function): void

> Executes input callback function after progress bar transition ends.

Parameter | Description
:- | :-
switchMode: Function | Function which will be executed after selection loading.

[Go to top](#)

---

# EventCollector

Stores eventListeners' information added to its instance and provides clearing function.

## Constructor

### new EventCollector(): EventCollector

Returns | Description
:- | :-
EventCollector | 

## Properties

Name | Description
:- | :-
collection: Array\<EventInfo\> | Stores all event listeners information.

## Methods

### attachEvent(target: Window|Document|HTMLElement, eventName: string, reference: any): void
> Adds event listener and stores the information.

Parameter | Description
:- | :-
target: Window\|Document\|HTMLElement | Event target.
eventName: string | Event name.
reference: any | Event callback reference.

### clearEvent(): void
> Removes all event listeners from each target.

[Go to top](#)