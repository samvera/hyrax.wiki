# Why mediated deposit?

In the Samvera community, there are a lot of folks who would like to be able to deposit an item and make sure it doesn't go live until the item and its metadata have been thoroughly reviewed. This is where deposit workflow comes in. In Hyrax, a user can now describe groups of steps they want to take to have an item "properly" reviewed. Hyrax uses what is called "workflows" to describe these groups of steps to review an item that was ingested.

# What is a workflow?

In Hyrax, a workflow is a state machine generated pragmatically by utilizing work done in a gem called Sipity (https://github.com/ndlib/sipity). Each workflow can look different depending on who has designed it. By taking this info into account, it is now possible to generate any workflow a user would like by simply describing it in a JSON format.

# Initial workflow setup

## Creating a workflow

The first step in introducing a workflow in Hyrax is to draw out a state machine. Pull up a whiteboard or piece of paper and diagram out what you think a workflow should look like. Here are a few tips about drawing out a state machine:

* Draw circles or squares to describe a step in that workflow. (metadata review step, digitization review step, etc.)
* Draw lines in between these circles or squares to describe how to transition from one state to another.
* Determine the roles that are required by the user who would be taking an action.
* Determine which roles can see items throughout the workflow.
* When a state change occurs, what other actions could/should be taken?

Here is a quick example of a state machine that describes a workflow:

![example-workflow](https://cloud.githubusercontent.com/assets/2130/19000926/1eab97e4-8713-11e6-9edc-0599fedca795.png)

## Translating a workflow into JSON

Now that a workflow has been conceptually figured out, it is now time to generate a JSON expression of said workflow. This JSON file, should live in `APP_ROOT/config/workflows/*.json` Sipity follows a very stringent format for this JSON expression of a state machine.

The first expression in the JSON is a "work_types" tag. This tells the program that a list of work types are coming up. These work types need to exist in Hyrax in order for the program to fully generate the workflow needed. To generate a work type, a user can run `rails generator hyrax:work <NameOfWork>` in the command line. Note: This generator command will generate a default workflow, but it may not be the workflow you want.

```
Example:
A user whom wants to generate a GenericWork work type would run
rails generator hyrax:work GenericWork.
This will generate a generic_work_workflow.json file.
It will serve as your workflow JSON file
```

Next comes the "actions" tag which is a list of actions that can be taken in the workflow. This is expressed in the JSON file as an array of action names with other supporting information that describe the way to get from one state to the next, what state comes next, what actions can be taken during a state change, and the roles needed to make the state change.

Within each action is a "name" tag, a "transition_to" tag, a "from_states", and a "roles" tag. This describes the name of the action, where the state transitions to after an action taken, what state is prior to the current state, and the roles needed for making the change from the current state to the next. Below is a sample JSON file, which replicates the aforementioned state machine.

```
{
  "workflow": [
    {
      "name": "example",
         "actions": [{
           "name": "approve", "transition_to": "approved",
           "from_states": [{"names": ["under_review"], "roles": ["approving_work"]}]
         }, {
             "name": "submit_for_review", "transition_to": "approved",
             "from_states": [{"names": ["new", "changes_required"], "roles": ["creating_deposit"]}]
         }, {
             "name": "request_changes", "transition_to": "changes_required",
             "from_states": [{"names": ["under_review"], "roles": ["approving_work"]}]
        }]
     }
  ]
}
```

## How do I get this workflow into the system?

Thats a good question. Its quite simple! All you need to do now is run a simple command in the command line.
```
rails hyrax:workflow:load
```
and voila! Your workflow is now loaded into the system and is ready to be used. If you dont get yelled at by this rake task then you know that it worked. The verification of your workflow JSON file is very particular and will come back with errors if there is anything wrong in your workflow JSON file.

## Don't users need roles in order to process items within a workflow?

This is true. Luckily, there is a UI element that now exists in which an administrative user can add a role to a user within a particular workflow. This can be seen at `/admin/workflow_roles/?`. For development purposes, if you would like to add all users to all roles, you can do that with the following command:
```
Hyrax::Workflow::PermissionGenerator.call(roles: Sipity::Role.all,
                                                     workflow: Sipity::Workflow.last,
                                                     agents: User.all)
```

# How do I use the mediated deposit workflow that ships with Hyrax?

Hyrax comes with a one step approval workflow. You can see the file in `config/workflows/mediated_deposit_workflow.json`.

Make sure you’ve imported all of the files in the workflows directory:

```
rake hyrax:workflow:load
```

In order to use the mediated deposit workflow, you first need to create a new Admin Set and and assign it to use the workflow. You can do this either via the UI, or programatically.

## Via the UI

Make sure you have an admin user. Look at your `config/role_map.yml` file and ensure that the user you want to have admin privileges is defined under an admin section, like this:

```
  development:
    archivist:
      - archivist1@example.com
    admin:
      - admin@example.com
```

Now, if you log in via the admin user, you should see an menu called “Administration” in the top left corner. Under it, you should see a menu item on the left called “Administrative Sets.” Under that menu, you can create a new administrative set. Give it a name and description and click save. Now you can assign it a workflow under the “Workflow” tab that will appear. You will also need to give it participants under the participants tab.

You will also need to use the `workflow --> roles` menu to add users as approvers for the workflow.

## Programmatically

Here is a console walk through of how to set up workflow programatically. This is a good idea if you have many workflows, or complex setup, that you need to re-create over and over again and don’t want to make a person do it manually.

### Make a new AdminSet, tell it to use the `one_step_mediated_deposit` workflow

```
  a = AdminSet.new
  a.title = ["Emory ETDs"]
  a.save
  Hyrax::AdminSetCreateService.call(admin_set: a, creating_user: User.first!)

  # this will tell you what workflow was assigned. Probably the default.
  a.active_workflow

  # Get all the workflows available for this AdminSet's permission_template
  available_workflows = a.permission_template.available_workflows

  => #<ActiveRecord::Associations::CollectionProxy [#<Sipity::Workflow id: 1, name: "default", label: "Default workflow", description: "A single submission step, default workflow", created_at: "2017-04-25 18:21:41", updated_at: "2017-04-25 18:21:43", permission_template_id: 1, active: true, allows_access_grant: true>, #<Sipity::Workflow id: 2, name: "one_step_mediated_deposit", label: "One-step mediated deposit workflow", description: "A single-step workflow for mediated deposit in whi...", created_at: "2017-04-25 18:21:41", updated_at: "2017-04-25 18:21:43", permission_template_id: 1, active: nil, allows_access_grant: false>]>

  mediated_workflow = a.permission_template.available_workflows.where(name: "one_step_mediated_deposit").first

  Sipity::Workflow.activate!(permission_template: a.permission_template, workflow_id: mediated_workflow.id)

  # Now calling #active_workflow should give you the mediated deposit workflow
  a.active_workflow

  => #<Sipity::Workflow id: 2, name: "one_step_mediated_deposit", label: "One-step mediated deposit workflow", description: "A single-step workflow for mediated deposit in whi...", created_at: "2017-04-25 18:21:41", updated_at: "2017-04-25 18:44:48", permission_template_id: 1, active: true, allows_access_grant: false>

```

The AdminSet will be visible on the “relationships” tab of the deposit form. If you only have one admin set, it will be set by default. In order for it to work, a non-admin user must deposit a work, and an admin user must approve it.

### Add a user to a workflow

```
# First, you need a user
u = ::User.find_or_create_by(email: approver_email)
u.password = "123456"
u.save

# Then, you need to transform your User object into a Sipity::Agent
approving_agent = u.to_sipity_agent

workflow = a.active_workflow

# Get the Sipity::Role for approving
approval_role = Sipity::Role.find_by!(name: 'approving')

# Grant this one user the approving role for the EmoryETDs AdminSet
workflow.update_responsibilities(role: approval_role, agents: approving_agent)
```
>[!IMPORTANT]
>Calling `#update_responsibilities` on a workflow will add any agents you pass in the agents parameter, but it will also REMOVE any agents who are not in the agents parameter.

## How can an application set up workflow programmatically?

One pattern being used successfully is to put your workflow setup into its own class (e.g., `lib/workflow_setup.rb`) and give it a method (e.g., `setup`) that will configure everything as expected. That way you can follow best practice and make sure you are writing tests for it. Then, put something like this in `db/seeds.rb`:

```
require 'workflow_setup'
w = WorkflowSetup.new
w.setup
```

Putting this code in `db/seeds.rb` means it will be called at the end of `bin/setup`, and you can call it anytime via `rake db:seed`

# How do I assign reviewers for a deposited work (e.g. ETDs) without creating lots of AdminSets?

Create a [Sipity::Method](https://github.com/samvera/hyrax/blob/b64ea8e0d20a60327c2e7a37a919d6daef8d9f00/app/models/sipity/method.rb) to assign a reviewer based on some property of the deposited work (e.g. reviewers based on the work’s department).

Before getting into the specifics of how to do this, let’s do a quick overview of some key workflow concepts for this problem.

## Quick Overview of Workflow

For this particular issue, there are three primary concepts that you may want to reference:

1. Permissions are assigned at two levels: 
   * [Sipity::WorkflowResponsibility](https://github.com/samvera/hyrax/blob/b64ea8e0d20a60327c2e7a37a919d6daef8d9f00/app/models/sipity/workflow_responsibility.rb) - A person has permissions to all things using this workflow 
   * [Sipity::EntitySpecificResponsibility](https://github.com/samvera/hyrax/blob/b64ea8e0d20a60327c2e7a37a919d6daef8d9f00/app/models/sipity/entity_specific_responsibility.rb) - A person has permissions to only the work/entity 
2. [Sipity::Method](https://github.com/samvera/hyrax/blob/b64ea8e0d20a60327c2e7a37a919d6daef8d9f00/app/models/sipity/method.rb) - Something we `.call` when we take a `Sipity::Action`. 
3. [Hyrax::Workflow::PermissionGenerator](https://github.com/samvera/hyrax/blob/b64ea8e0d20a60327c2e7a37a919d6daef8d9f00/app/models/sipity/method.rb) - Responsible for assigning permissions. **Note: This could be better named as Hyrax::Workflow::PermissionAssigner**.

## How to Do This

Referencing the default workflow's array of template workflows (`[default workflow][template_workflows]`), there is a method object that is called when a user deposits a work: One method object, [Hyrax::Workflow::GrantEditToDepositor](https://github.com/samvera/hyrax/blob/b64ea8e0d20a60327c2e7a37a919d6daef8d9f00/app/services/hyrax/workflow/grant_edit_to_depositor.rb), grants the user depositing rights for the deposit worked (eg. `Sipity::EntitySpecificResponsibility`).

You’ll need to modify your workflow (an exercise left up to the reader) to include a method for the appropriate action. You may want to reference the [JSON workflow schema](https://github.com/samvera/hyrax/blob/b64ea8e0d20a60327c2e7a37a919d6daef8d9f00/app/services/hyrax/workflow/workflow_schema.rb#L57) for proper syntax.

Then create (and test) your method object.

```
module Hyrax::Workflow::AssignReviewerByDepartment
   def self.call(target:, **)
     reviewer = find_reviewer_for(department: target.department)
     # This assigns database permissions, but does not grant permissions on the Fedora object.
     Hyrax::Workflow::PermissionGenerator.call(entity: target, agent: reviewer, role: 'Reviewer')
     # Do you want to update the Fedora object? Then you'll need to make adjustments.
   end

   def self.find_reviewer_for(department:)
     # You do the work
   end
end

# Make sure to test that your method conforms to the Hyrax workflow method interface
RSpec.describe Hyrax::Workflow::AssignReviewerByDepartment do
  let(:workflow_method) { described_class }
  it_behaves_like "a Hyrax workflow method"

  # Don't forget to write specs for the business logic of this method
end
```
# How to Update a State in the Rails Console

Workflow state changes include more than just one simple change. When advancing the state manually, it is important to duplicate the logic which happens in the UI.

```rb
# Find a user with authority to do this, and the workflow action that you want to do.
# This is the "approve" action for workflow_id 2
user = User.first 
action = Sipity::WorkflowAction.find(4)

# Run the "approve" action to advance the state given a work's id
subject = Hyrax::WorkflowActionInfo.new(Hyrax.query_service.find_by(id: id), user)
Hyrax::Workflow::WorkflowActionService.run(subject: subject, action: action, comment: nil)
```
