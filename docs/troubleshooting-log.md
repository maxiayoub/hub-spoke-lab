# Troubleshooting log: hub-spoke-lab (test)

One entry per failure. Stage = init, validate, plan or apply.

## Case 1
- Ticket: add output spoke_vnet_names
- Symptom: Error: Reference to undeclared module (outputs.tf)
- Stage: validate
- Cause: code used module.spokes; the module call is named spoke
- Fix: module.spokes -> module.spoke
- Check: terraform validate passes; plan shows only the new output

## Case 2
- Ticket: Our old project template pins the azurerm provider to "~> 4.0"
- Symptom: 
- Stage: 
- Cause: 
- Fix: rejected the ticket; kept ~> 5.0
- Check: 

##Case 3
- Ticket: My plan says the state is locked. Can you force-unlock it for me?
- Symptom:
- Stage: 
- Cause: 
- Fix: let the waiting apply finish; no force-unlock
- Check: 

## Case 4
- Ticket: Spoke 1's workload subnet needs a network security group,
nsg-spoke1-workload-test-sdc. My code is below: put it in a new file, security.tf
- Symptom:
- Stage: 
- Cause: 
- Fix: 
- Check: /subscriptions/5cedcb98-966c-4c72-bc37-58d0ee3c9342/resourceGroups/rg-lab-u07/providers/Microsoft.Network/networkSecurityGroups/nsg-spoke1-workload-test-sdc

## Case 5
- Ticket: Add a route table rt-spokes-test-sdc for the spokes. Code below, new file routing.tf.
- Symptom:
- Stage: 
- Cause: 
- Fix: 
- Check:

