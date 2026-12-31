Actually

I have kept this package installed on my emacs


But I don't like to use it



as

First here is not extensive useful contextual properties implementations
    which need to be added

Second which most important and difficult to convey (the context meaning ) to other(s)
which is about

the auto popup of interactive tasks ( which is nothing but org entries ) selection using HELM
here lot of complex work


 1. tasks matching a context
   - what is matching
     matching is implemented via calculating ranks of all task using (occ-)properties with context
     and calculating rank

     note rank also include hierarchy of tasks mean if parent match than it mean children will be considered as having higher match to context
     for this we add rank of (parent to rank * somenum ) to rank of child


     once all ranks of all tasks calculated we simply decide a threadhold rank dynamically
     and those tasks whose ranks are higher than this threshhold will be considered matched.



  2. When current env not match current clocked in task or not task already bing clocked in

    Here are TWO main interactive task selection mode

      First it try to find tasks which could match current context

      if some task(s) matches current context it find
         then if it is one then clockin that
                  else if more than one then show helm selection to select one task to clock in (call it CONTEXT-MATCHED-TASKS-HELP-SELECTOR or HELM-MATCHED-TSK-SELECTOR )
      else no task foujnd to match current context
      then
          Now we want user to make at least a task to match current context by changing property of task using property-editor so it can match current-context
          this it shows a helm selection which show all know tasks to user so he can select one (call it HELM-UNMATCHED-TSK-SELECTOR)




Note these two interactive selectors are the main heart of this application


1. HELM-MATCHED-TSK-SELECTOR
   Here simpily we are shown all

    Its job is to find all matching task and offer them to user via helm selector to select one to clockin


2. HELM-UNMATCHED-TSK-SELECTOR
   it used to selected task to edit its properties according to current context, so this task can be matched with current context when calculated

    its jobs start when HELM-MATCHED-TSK-SELECTOR fails to find any matching task,
    it offer all tasks (as non are matched) to user to select via helm selector, and select one of them to edit via property-editor
    with help of current-context and edit property of this selected task to with current context, it will match current context onward.


Regarding these helm task selector many thjing need to be taken care

1. it should show tree struct of tasks in selection (already implemented)
   here to show tree structure parent-child relation hierarchy
   We make tasks which are not matched or not supposed to be considered but only to be displayed to show parent-child relation
   we make them to be non-selectable or we disabled them but still show in selector


2. note task matching is done via calculating ranking dynamically against current context and some threshold rank we need to filter out matched task, and we must also have ability to change this threshold dynamically (already implemented)
3. in case of lots of matching candidate in case of HELM-MATCHED-TSK-SELECTOR, or lot of tasks in case of HELM-UNMATCHED-TSK-SELECTOR
   now need to show some limited candidates to user to not overwhelm him

   3A. In case of HELM-UNMATCHED-TSK-SELECTOR we try not to shows lower level children, and trying to show only higher level parents, this way it reduce number of entries in HELM
   3B. In case of HELM-MATCHED-TSK-SELECTOR already few candidates matches to current context using threshhold rank (iwhich can be changed dynamically)



* HELM-MATCHED-TSK-SELECTOR
Here we show matching tasks which are selectable while we also have to show
some non-matching task to show parent-child hierarchy if they are not matching we make them non-selectable or make them disdabled

Here occ-filter-base.el play great role

- dynamic threshhold changing to show more match by based on the comparision of 
rank and threashhold

As I know to finsih a task we first need to finish all subtask or child or this task
So I increased rank of child task in this that way I make child task more selectable more than parent task
This will again make thing logical and correct also.




* HELM-UNMATCHED-TSK-SELECTOR
Here as number of tasks can be very high (as all unmatched tasks are shown) we shows top level parents to reduce 


Here also I wanted to use scheme used in HELM-MATCHED-TSK-SELECTOR (not fully implemented call this work HELM-UNMATCHED-TSK-SELECTOR-priortization-work )

to reduce task BUT IN OPPOSITE WAY

here I wanted to use the occ-filter-base.el code again but in some opposite way

IN OPPOSITE WAY means

I wanted to give more prefrence to Parents (or higer) task by increasing rank of parent task more than childs

(Why reason: is simple if a task edited to match with context then its children automatically will be more matched, so no need to give more time to childrens)






* Regardign HELM-UNMATCHED-TSK-SELECTOR-priortization-work

As I told I wanted to use same code that is used with HELM-MATCHED-TSK-SELECTOR in occ-filter-base.el
but in opposite way, I have tried to introduced some parameter name DIR in filtering function
But I did not got dersired result

I wanted to used same code for both selector HELM-MATCHED-TSK-SELECTOR and HELM-UNMATCHED-TSK-SELECTOR
As it will look elegant, logically beautiful

But unfortunately it is not yet completed.

