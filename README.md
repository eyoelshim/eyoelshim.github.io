# Holistic Signature Work Reflection

**Eyoel (Eyu) Woldehawariat | CISC480 Senior Capstone | Fall 2026**

## The problem I care about

The theme I keep coming back to is pretty simple: technology only matters if it actually works for the people who depend on it. I care about building things that people can trust, things that help communities make better decisions, whether that is a city tracking its sustainability goals, a landlord in Addis Ababa collecting rent, or a staff member trying to find a policy on a university intranet.

This connects directly to the St. Thomas mission of educating people who think critically, act wisely, and work skillfully to advance the common good. For me, "work skillfully" is the part computer science covers. But working skillfully on the wrong problem, or building something nobody can rely on, does not advance anything. The rest of my education is what taught me to ask who the work is for and whether it holds up once it leaves my laptop.

I look at this problem through two lenses besides computer science: **business** and **statistics**. Computer science taught me how to build systems. Business taught me to think about the people paying for, using, and depending on those systems. Statistics, through my Applied Statistics minor, taught me to be honest about what data does and does not tell you.

## How computer science and business shaped how I see it

The clearest example of these lenses working together is YegnaBet, the property management platform I built on my own (https://yegnabetpms.com/). The situation was that property owners in Ethiopia and in the diaspora here in the US had no good way to manage rentals and payments across two countries. The obstacle was that I was one person trying to support two currencies, two payment systems, and sensitive tenant data. On the technical side, I built a multi tenant platform with Next.js, TypeScript, Prisma, and PostgreSQL, with role based access for landlords and tenants, encryption for sensitive data, and Chapa payments for Ethiopia. But the result, nearly 600 signups including organic users from Ethiopia, did not come from the code alone. It came from treating it like a business: running an email campaign to property owners, using analytics to see what people actually did, and changing the product based on that.

That project changed how I think about technology's role in society. When I started college I mostly thought of software as a skill. YegnaBet showed me software is also a responsibility. If I mess up a payment flow or leak tenant information, a real family in another country feels it. That is why security and access control stopped being checklist items for me and became the first things I think about.

My internship at EBM Software / BlueOps Partners pushed the business lens even further. I was building Azure data pipelines and Power BI dashboards for a private equity consulting firm supporting M&A due diligence. What mattered there was whether the numbers were right, because they fed decisions worth millions of dollars.

## Failure, learning, and change

That internship is also where my most useful failure happened. Early on, I was building an Azure Data Factory pipeline to move data from a client's ERP system into the data lake. The pipeline ran and showed as successful, so I assumed I was done. I had not checked the data itself. Some records were missing and a few fields did not match the source, and a teammate caught it during review before it reached any reports. That one was on me.

This is where my statistics background clicked in a way it had not in class. A green checkmark is not evidence that the data is correct. Now I validate the data, not just the job. I compare row counts and key fields against the source, add checks that flag missing or unexpected values, and build monitoring in from the start. That habit is what led to the Power BI and Azure Monitor dashboards I built later, which helped cut pipeline failures by 30%. This is the story I would tell if an interviewer asked about a time I made a mistake.

## Teamwork and the common good: GreenStep

My capstone brought all of this back to the common good in a more direct way. Our four person team worked on GreenStep, a sustainability challenge app for our community partner, the MPCA GreenStep Cities program. The situation was that the admin console and the user app had been built on separate stacks with separate databases, so they did not work as one product. The obstacle was that the partner was worried about scaling, and the admin console was running on a limited free tier. Our team decided to standardize on one stack (Next.js, Clerk, Prisma, Neon Postgres, and Vercel) and rebuild the admin console on it. My part was building the Users views and handling the role based access control testing and hardening. The result was a fully functioning MVP that we presented to our community partners, set up for the next capstone team to keep building on.

GreenStep taught me as much about people as about code. Working with a real partner meant translating their concerns, like "will this scale?", into technical decisions, and then explaining those decisions back in plain language. It also meant trusting teammates with their pieces and making sure my piece fit theirs.

## How my technical and soft skills work together

Looking back, my non technical experiences carried just as much weight as my CS classes. Working as a Purchasing Assistant since 2022, I manage over 100 vendor records a month in Ellucian Banner and catch compliance problems before payments go out. That job taught me attention to detail and how to handle confidential information carefully, which is exactly the mindset I needed when the BlueOps pipeline failed. As a web developer at St. Thomas for over three years, I learned to build for students, faculty, and staff who just want things to work, and I used usage data to improve pages and raise engagement by 20%. Technical skill gets the thing built, but communication, ownership, and judgment make it something people can use.

## Beyond graduation

In January I start as an EMS Engineer at Geronimo Power, a renewable energy company. That feels like a natural continuation of this theme. Energy systems are a place where reliable data and trustworthy software directly affect communities and the environment, and the lessons from GreenStep and BlueOps about validating data and building for the people who depend on a system apply directly.

To keep growing, I plan to keep building on the technical side with energy and industrial data systems, and keep working on my soft skills by owning projects and communicating clearly with people outside of tech. Down the road I am planning to go back for a master's degree after a few years of work. St. Thomas gave me the technical foundation, but more importantly it taught me to keep asking who my work is for, and that is the question I plan to keep asking.
