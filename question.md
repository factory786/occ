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
                  else if more than one then show helm selection to select one task to clock in (call it CONTEXT-MATCHED-TASKS-HELP-SELECTOR or HELM-MATCHED-TSK )
      else no task foujnd to match current context
      then
          Now we want user to make at least a task to match current context by changing property of task using property-editor so it can match current-context
          this it shows a helm selection which show all know tasks to user so he can select one (call it HELM-UNMATCHED-TSK)




Note these two interactive selectors are the main heart of this application

1. HELM-UNMATCHED-TSK
   it used to selected task to edit it propert according to current context, so this task can be matched with current context when calculated

2. HELM-MATCHED-TSK
   Here simpily we are shown all


Regarding these helm task selector many thjing need to be taken care

1. it should show tree struct of tasks in selection (already implemented)
2. note task matching is done via calculating ranking dynamically against current context and some threshold rank we need to filter out matched task, and we must also have ability to change this threshold dynamically (already implemented)
3. in case of lots of matching candidate in case of HELM-MATCHED-TSK, or lot of tasks in case of HELM-UNMATCHED-TSK
   now need to show some limited candidates to user to not overwhelm user

   3A. In case of HELM-UNMATCHED-TSK we try not to shows lower level children, and trying to show only higher level parents, this way it reduce number of entries in HELM
   3B. In case of HELM-MATCHED-TSK already few candidates matches to current context using threshhold rank (iwhich can be changed dynamically)



* HELM-UNMATCHED-TSK

 Here as number of tasks can be very high (as all unmatched tasks are shown) we shows top level parent


* HELM-MATCHED-TSK
 
