# Terraform Interview Q&A — Simple English
*Based on Terraform Zero to Hero playlist (Day 0–Day 7)*

---

## Day 1: Basics

**Q1. What is Terraform?**
A: Terraform is a free tool that lets you create and manage cloud infrastructure (like servers, databases) using code instead of clicking buttons manually.

**Q2. What is IaC (Infrastructure as Code)?**
A: It means writing your infrastructure setup as code files, so you can create, change, or delete resources by running that code — instead of doing it by hand every time.

**Q3. Why use Terraform instead of manually creating resources in AWS console?**
A: Because code is faster, repeatable, less error-prone, can be reused, and can be tracked using version control (like Git). Manual work is slow and easy to mess up.

**Q4. What language does Terraform use?**
A: HCL — HashiCorp Configuration Language. It's simple and easy to read.

**Q5. What is a "provider" in Terraform?**
A: A provider is a plugin that connects Terraform to a cloud platform (like AWS, Azure, GCP) so Terraform can create resources there.

**Q6. What is a "resource" in Terraform?**
A: A resource is one piece of infrastructure you want to create — like one EC2 server, one S3 bucket, one database.

**Q7. What are the main Terraform commands and what do they do?**
A:
- `terraform init` – sets up the folder, downloads the provider plugins.
- `terraform plan` – shows what will happen (what will be created/changed/deleted) without doing it yet.
- `terraform apply` – actually creates/updates the resources.
- `terraform destroy` – deletes all the resources.

**Q8. What is the Terraform state file?**
A: It's a file (`terraform.tfstate`) where Terraform keeps track of what resources it has created and their current details. Terraform uses it to know what already exists.

**Q9. What is "desired state" vs "current state"?**
A: Desired state = what you wrote in your code (what you want). Current state = what's actually running in the cloud right now. Terraform compares both and fixes any difference.

**Q10. Why should you not edit the state file manually?**
A: Because it can break things. The state file is very sensitive — one wrong edit can make Terraform lose track of your real resources, causing errors or accidental deletion.

---

## Day 2: Variables, Outputs, Functions

**Q11. What is a variable in Terraform?**
A: A variable is a placeholder for a value that can change, like instance type or region. Instead of hardcoding, you use a variable so the same code can work for different situations.

**Q12. How can you give values to variables?**
A: A few ways:
- Using a `.tfvars` file
- Typing it directly when running the command (`-var`)
- Setting an environment variable
- Using a default value in the code

**Q13. What is an "output" in Terraform?**
A: An output shows a value after Terraform finishes running — like showing the public IP of a server you just created. It's also used to pass info between modules.

**Q14. What is the difference between a variable and a local value?**
A: A variable is something the user can set from outside. A local value is set inside the code itself, just to avoid repeating the same expression again and again.

**Q15. What does `terraform fmt` do?**
A: It automatically formats your code neatly (spacing, alignment) so it looks clean and follows Terraform's standard style.

**Q16. What does `terraform validate` do?**
A: It checks if your code has any syntax errors, without actually creating anything.

**Q17. What is the difference between `terraform plan` and `terraform validate`?**
A: `validate` only checks if the code is written correctly. `plan` actually checks against real cloud data and shows what changes would happen.

---

## Day 3: Modules

**Q18. What is a module in Terraform?**
A: A module is a group of Terraform files bundled together so you can reuse the same setup again and again, instead of rewriting the same code every time.

**Q19. Why do we use modules?**
A: To avoid repeating code, keep things organized, make it easy to reuse the same setup for different projects, and keep configurations consistent across teams.

**Q20. What is a "root module" and a "child module"?**
A: The root module is your main working folder. A child module is a smaller reusable module that the root module calls into.

**Q21. What is a "data source" in Terraform?**
A: A data source is used to read information about something that already exists (created outside Terraform or by someone else) — Terraform doesn't manage it, it just fetches info about it.

**Q22. What is the difference between a "resource" and a "data source"?**
A: A resource is something Terraform creates and manages. A data source is something Terraform only reads — it does not create or change it.

**Q23. What is the Terraform Registry?**
A: It's an online library (registry.terraform.io) full of ready-made modules and providers you can directly use in your code instead of writing everything from scratch.

---

## Day 4: State Management & Collaboration

**Q24. Why do we use Git with Terraform?**
A: To track changes in code, work as a team, review changes before applying them, and keep a history of what was changed and by whom.

**Q25. What should you NOT put in Git when using Terraform?**
A: Never commit the state file (`terraform.tfstate`) or files with secrets/passwords (like `.tfvars` containing credentials). Use `.gitignore` to keep them out.

**Q26. What is a "backend" in Terraform?**
A: A backend is the place where Terraform stores the state file. It can be local (on your computer) or remote (like AWS S3), which is better for teams.

**Q27. Why use a remote backend like S3 instead of storing state locally?**
A: So the whole team can access the same, up-to-date state file. If state is only on one person's laptop, others can't work properly and things get out of sync.

**Q28. What is "state locking" and why is it needed?**
A: State locking stops two people from running Terraform at the same time on the same state file. Without it, two changes could clash and corrupt the state.

**Q29. How is state locking usually implemented with S3?**
A: By using a DynamoDB table alongside the S3 backend. DynamoDB holds a "lock" while someone is running Terraform, so no one else can run it at the same time.

**Q30. What is "drift" in Terraform?**
A: Drift happens when someone changes real infrastructure manually (outside Terraform), so the actual setup no longer matches what's in the state file or code.

**Q31. How do you fix drift?**
A: Run `terraform plan` to see the difference, then either run `terraform apply` to bring it back to the code's setup, or use `terraform import` to bring the manual change into Terraform's control.

---

## Day 5: Provisioners

**Q32. What is a provisioner in Terraform?**
A: A provisioner runs a script or command on a resource right when it's being created or destroyed — for example, installing software on a new server.

**Q33. What is the difference between `local-exec` and `remote-exec`?**
A:
- `local-exec` – runs the command on your own computer (the machine running Terraform).
- `remote-exec` – runs the command on the new resource itself (like inside the new server, over SSH).

**Q34. Why are provisioners considered a "last resort"?**
A: Because they're not as reliable — they can fail silently, are hard to test, and don't fit well with Terraform's normal way of managing state. It's usually better to use other tools (like Ansible) or built-in options (like `user_data`) for setup tasks.

**Q35. What does `on_failure` do in a provisioner?**
A: It controls what happens if the provisioner fails. `on_failure = fail` stops everything (default). `on_failure = continue` ignores the failure and moves on.

---

## Day 6: Workspaces

**Q36. What is a Terraform workspace?**
A: A workspace lets you use the same Terraform code to manage different environments (like dev, staging, prod) while keeping their state files separate.

**Q37. How do you create and switch workspaces?**
A: 
- `terraform workspace new dev` – create a new workspace
- `terraform workspace select prod` – switch to another workspace
- `terraform workspace list` – see all workspaces

**Q38. What is the risk of using workspaces instead of separate projects for each environment?**
A: Since all environments share the same code, a mistake in the code can affect all of them at once. Some teams prefer fully separate folders/repos for stronger safety, especially for production.

---

## Day 7: Security (Vault)

**Q39. What is HashiCorp Vault?**
A: Vault is a tool to safely store and manage secrets — like passwords, API keys, and tokens — so you don't have to write them directly in your Terraform code.

**Q40. Why shouldn't you hardcode passwords/secrets in Terraform files?**
A: Because anyone who sees the code (or the file gets committed to Git) can see the secret. Using Vault or similar tools keeps secrets safe and separate from code.

**Q41. How does Terraform use Vault?**
A: Terraform can call Vault as a data source to fetch a secret at run time, so the actual password/key is never written in the `.tf` file.

---

## Common "Big Picture" Questions (Often Asked in Interviews)

**Q42. What is idempotency, and how does Terraform use it?**
A: Idempotency means running the same code multiple times gives the same result without extra unwanted changes. Terraform checks the current state before making changes, so it only changes what's actually different.

**Q43. How does Terraform know the order to create resources in?**
A: It builds a dependency graph. If one resource refers to another (like using its ID), Terraform knows to create that one first. You can also force an order using `depends_on`.

**Q44. How do you manage Terraform code across a team safely?**
A: Use Git for version control, remote backend (like S3) for shared state, state locking (like DynamoDB) to avoid clashes, modules for reusable code, and pull requests for reviewing changes before applying.

**Q45. What is the difference between Terraform and tools like Ansible/Chef/Puppet?**
A: Terraform is mainly for creating infrastructure (servers, networks, databases). Ansible/Chef/Puppet are mainly for configuring software inside servers that already exist. Some overlap exists, but their main jobs are different.

**Q46. What is `terraform import` used for?**
A: It's used to bring existing infrastructure (created outside Terraform, like manually in the AWS console) under Terraform's management, so Terraform can track and control it going forward.

**Q47. What happens if you delete the state file by mistake?**
A: Terraform "forgets" what it created. It will think nothing exists and may try to create duplicate resources. You'd need to recover the state file (from backup) or use `terraform import` to rebuild it.

---

## Quick Command List (for last-minute revision)
```
terraform init        -> set up the folder
terraform validate    -> check code for errors
terraform fmt         -> clean up code formatting
terraform plan        -> preview changes
terraform apply       -> make the changes
terraform destroy     -> delete everything
terraform state list  -> see resources tracked in state
terraform import      -> bring existing resource under Terraform
terraform workspace   -> manage environments (dev/stage/prod)
terraform output      -> show output values
```

---

## How to Use This Before an Interview
1. Read through once fully.
2. Cover the answers and try to say them in your own words.
3. Focus extra on: state file, remote backend + locking, modules, and the plan/apply/destroy commands — these come up the most.
