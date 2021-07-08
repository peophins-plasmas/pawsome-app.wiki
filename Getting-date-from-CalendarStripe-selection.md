To get this feature to work on the CalendarScreen page, we have to import the react hook useRef.

useRef allows us to use the "ref" property on components, which essentially sets a "this"-type reference without using "this". The useRef hook is invoked as const calRef = useRef(). (calRef for 'calendar reference'). In the CalendarStripe component, the ref property is set to calRef. Through some voodoo, this allows onDateSelected to refer to the CalendarStripe component's selected date, which can then be used in a callback to change the setSelDate (for 'set Selected Date'; ie, local state via the useState hook).

Thus, selDate is the selected date of the calendar, a nice juicy variable we can use for later logic.