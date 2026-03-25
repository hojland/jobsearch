# Interview Preparation Guide

## STAR Format

Structure answers as: **Situation** (context), **Task** (your responsibility), **Action** (what you did), **Result** (outcome).

Keep answers to 1-2 minutes. Be specific. End with what you learned or would do differently.

## Ready-Made STAR Examples

### 1. Gefion Supercomputer — Foundation Model Training (Technical Ambition & Initiative)
**S:** At Go Autonomous, our production models relied on off-the-shelf encoder models that had limited multilingual support and short context windows — a real bottleneck for processing diverse B2B documents.
**T:** I needed to find a way to train a custom foundation model that could handle multilingual documents with longer context, but we didn't have the compute infrastructure for it.
**A:** I wrote and submitted a competitive application for access to Denmark's Gefion supercomputer (NVIDIA DGX). After winning access, I designed the model architecture: an XLM-R-based textual backbone trained on FineWeb-2 with GQA, RoPE, and FlashAttention-2, fused with a SwinV2 visual backbone via attention layers. I managed the distributed training across 100+ GPUs on multiple node clusters using Slurm, debugging scaling issues and optimizing data pipelines.
**R:** We got a custom multilingual encoder model with a much longer and more flexible context window than anything available on the market. The project also built deep expertise in distributed training that benefited the whole team.
**Use for:** "Tell me about your most technically ambitious project", "Describe a time you took initiative", "How do you handle resource constraints"

### 2. ML Platform from Zero (Building & Scaling Systems)
**S:** When I joined Go Autonomous, there was no ML infrastructure — the company was running everything as a monolith with no clear path to scaling.
**T:** I needed to design and build the entire ML production platform from scratch, making it scalable enough to handle the company's growth trajectory.
**A:** I architected the move from monolith to microservices, designed the Kubernetes cluster on GCP with GPU-enabled node pools, and implemented everything as Infrastructure-as-Code using Terraform. I set up CI/CD with GitHub Actions, designed deployment standards (DNS, ingress, autoscaling, HTTPS), and managed the cluster through four years of major infrastructure evolution — upgrading Istio, Knative, Prometheus+Grafana, and OpenTelemetry.
**R:** The platform scaled from zero to production handling 50,000+ emails per day, 75,000+ PDF pages daily, and 5,000+ images per day with real-time classification. The horizontal autoscaling design meant we could handle traffic spikes without manual intervention.
**Use for:** "Tell me about building something from scratch", "Describe your infrastructure experience", "How do you approach system design"

### 3. Growing the ML Team (Leadership & Culture)
**S:** As Go Autonomous grew from early-stage startup to funded scale-up, we needed to expand the ML team while maintaining quality and velocity.
**T:** I was responsible for hiring ML engineers and establishing the development culture — how we build things together.
**A:** I led hiring and onboarding for new ML engineers. With support from colleagues, I introduced development principles that stuck: semantic versioning, changelog discipline, sound software design principles. I involved team members in planning their own tasks because I believe it creates ownership and motivation. I also led architectural planning and the long-term technical roadmap for the ML platform.
**R:** The team grew successfully and the practices we introduced are still in use today. The key learning was that "boring" process stuff — versioning, changelogs, clear standards — is what makes fast-moving teams actually work.
**Use for:** "Tell me about your leadership experience", "How do you build team culture", "How do you handle growing a team"

### 4. Agentic Engineering Adoption (Technology Champion)
**S:** At Go Autonomous, I saw the potential of agentic coding tools like Cursor and Claude Code to significantly accelerate our development workflow, but the company had no policy on AI coding tools.
**T:** I needed to get these tools approved through security review and demonstrate their value to drive adoption across the engineering team.
**A:** I prepared the security review case, addressed concerns about code privacy and IP, and worked with the security team to establish guidelines. After approval, I spearheaded adoption by demonstrating the tools in practice and helping colleagues get productive with them.
**R:** The company adopted agentic engineering tools, accelerating development velocity. This also led to my deeper interest in agentic frameworks, which I'm now building on with Yomiro.
**Use for:** "Tell me about introducing new technology", "How do you drive change in an organization", "Give an example of being an early adopter"

### 5. Cloud Migration at Nuuday (Stakeholder Management & Technical Delivery)
**S:** At Nuuday, the data science team was working on local servers with no cloud infrastructure. As a telco with strict compliance requirements, migrating to cloud was both technically and organizationally complex.
**T:** I was put in charge of setting up and maintaining the development and production environment in AWS.
**A:** I set up EC2 instances, ECS clusters, MLflow and Jenkins servers, and later migrated some services to Kubernetes. Everything was managed as Infrastructure-as-Code using Terraform and CloudFormation. I had to balance the data scientists' need for flexibility with enterprise security and compliance requirements.
**R:** The team successfully migrated from local servers to cloud, enabling better collaboration, reproducibility, and scaling of ML workloads. The IaC approach meant the infrastructure was documented, version-controlled, and reproducible.
**Use for:** "Tell me about a migration project", "How do you work with stakeholders", "Describe managing competing priorities"

### 6. Yomiro — Building Your Own Product (Entrepreneurship & Full-Stack Ownership)
**S:** After leaving Go Autonomous, I identified a gap in the manufacturing sector: small-to-mid manufacturers need operations intelligence but can't afford dedicated platform teams.
**T:** I set out to build Yomiro — an agent-first IoT platform that makes manufacturing operations intelligence accessible through AI agents.
**A:** I'm building the full stack: FastAPI backend, React frontend, Terraform/Kubernetes infrastructure, MQTT device communication, computer vision with SAM3 for quality inspection, and an agent platform with chat interfaces and autonomous scheduled tasks. I'm applying everything I learned about platform engineering, ML systems, and product development.
**R:** Yomiro is in active development. The experience has deepened my full-stack product skills and confirmed my passion for building from zero. It demonstrates that I can own an entire product end-to-end.
**Use for:** "Why did you leave your last job", "Tell me about a side project", "What are you working on now"

## Common Tough Questions

### "Why did you leave Go Autonomous?"
> I spent nearly four years building the ML platform from zero to scale — it was an incredible journey. I left because I wanted to apply everything I'd learned to building my own product (Yomiro), an agent-first IoT platform for manufacturing. Now I'm looking for my next challenge where I can combine deep ML work with the kind of team leadership and platform building I love.

### "You don't have a PhD — how do you approach research roles?"
> My MSc in Quantitative Economics gave me strong foundations in statistics and mathematical modelling. But more importantly, I've done real research in production: designing a custom foundation model architecture, winning supercomputer access, and training across 100+ GPUs. I learn by building, and I bring the engineering rigor to make research actually ship.

### "Where do you see yourself in 5 years?"
> I want to be a technical leader who's still close to the code — whether that's a Staff ML Engineer shaping architecture across teams, or a Chapter Lead building and growing a world-class ML team. I'm drawn to roles where I can combine deep technical work with mentoring and strategic direction.

### "What's your biggest weakness?"
> I can be impatient with slow decision-making processes. I've learned to balance this — I now invest more time upfront in getting alignment, which actually speeds things up in the long run. But I'm honest that highly bureaucratic environments aren't where I do my best work.

### "Why this company specifically?"
> Customize per company. Must reference: specific projects, company values, market position, or team structure. Never give a generic answer.

## Questions You Should Ask Interviewers

### About the Role
- "What does a typical week look like in this role?"
- "What would success look like in the first 6 months?"
- "What's the biggest challenge the team is facing right now?"

### About the Team
- "How big is the team, and how do you divide work?"
- "What does the development/project lifecycle look like, from idea to production?"
- "How do you onboard new team members?"

### About Tech & Growth
- "What's your current tech stack for [relevant area]?"
- "Is there room to grow into more architectural or strategic decisions?"
- "How does the team stay current with new tools and methods?"

### About Culture (use these to prevent disappointment)
- "How would you describe the team culture?"
- "What does professional development look like here?"
- "Is there flexibility for remote/hybrid work?"
- "What's the balance between development/new projects and maintenance work?"
- "How would you describe the leadership style in this team?"
- "What do people who thrive here have in common?"

## Phone/Video Interview Tips
- Have STAR examples written out (use this file)
- Keep a glass of water nearby
- Smile when speaking (it changes your tone)
- Ask for clarification if a question is vague
- It's OK to take 5 seconds to think before answering
- End with: "Is there anything else you'd like to know about my background?"

## After the Application (Best Practice)

### Follow-Up Etiquette
- **Don't call to "stand out"** or to learn more about the role post-submission - this risks a negative impression
- If the employer specified a timeline, respect it and wait
- If no timeline was given and significant time has passed (2+ weeks), a brief call to ask about status is acceptable
- If you have genuinely new, relevant information to share, a short follow-up is fine

### Thank-You Notes
- When you receive any update (interview invitation, rejection, or status update), send a brief thank-you message
- Express appreciation for their time and the process
- Keep it short (2-3 sentences)

## Roleplay Guidelines
When the user asks for interview practice:
1. Ask which role/company to simulate
2. Start with easy warm-up questions ("Tell me about yourself")
3. Progress to role-specific technical questions
4. Include 1-2 behavioral questions using the competencies from the job posting
5. End with a tough question or curveball
6. After each answer, give brief feedback: what worked, what to sharpen
7. Suggest which STAR example would work best for each question
