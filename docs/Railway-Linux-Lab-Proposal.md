# **Railway LinuxLab – From Research Project to Viable Open-Source Ecosystem**

## **Starting Point**

The Automated Train research project has been completed, and the final report has been published. In it, we document our conviction that the reuse of an ISO 26262 ASIL B-certified Linux-based operating system from the automotive industry for applications with SIL 2 requirements in the railway sector is technically feasible. However, we also highlight the challenges and describe the steps necessary to make a Linux-based *Safe High Performance Compute Platform* (SOHPC) with the characteristics envisioned by OCORA and Europe’s Rail (ERJU) available.

As a concrete step along this path, we have proposed the establishment of a Railway LinuxLab, modeled after the SAP LinuxLab. In my previous role at Red Hat, I worked with SAP as a partner and customer for a long time and therefore have inside knowledge of the LinuxLab. During discussions at the Open Source Summit Europe in Prague in early October 2026, I noticed, on the one hand, great interest in this proposal and, on the other hand, unanswered questions about what such a Railway LinuxLab might actually look like and how it could function.

Based on my experience with the Automated Train project, I do not wish to once again take on the role of the person who has to convince decision-makers in the railway sector to embrace this idea. However, I would like to explain my personal perspective on the technical, economic, and organizational prerequisites that would need to be established for a Railway LinuxLab.

## **What We Can Learn from the SAP LinuxLab**

The SAP LinuxLab emerged from a simple realization: Developing a Linux operating system is not SAP’s core business. Nevertheless, the quality of SAP solutions depends significantly on the reliability, performance, compatibility, and long-term maintainability of the underlying platform. SAP therefore did not simply pass on requirements and specifications to its supply chain. Instead, the company helped shape the emergence of an ecosystem in which hardware, operating systems, and applications can be jointly integrated, tested, released, and supported over the long term.

Customers purchase hardware, operating systems, and SAP software in various commercial configurations; partners integrate these components into production systems. It is crucial that all parties involved can rely on the proven quality and compatibility of the platform within the shared ecosystem.

Another effect—one that is particularly important for open source—arises from the feedback loop into the shared software projects. Problems identified during integration and testing can be resolved through the distributors and their upstream work on the Linux kernel and other open-source components. In this way, the ecosystem not only improves the platforms for SAP applications but also contributes to the quality of their shared technological foundation. This effect requires that insights and corrections actually flow back into the projects.

The requirements for a safety-critical railway platform naturally differ from those for SAP platform certification. What is transferable is not the specific certification process, but the principle of joint, permanently organized quality assurance and its economic integration.

## **Who Must Take Responsibility in the Railway Sector**

The roles within the SAP ecosystem cannot be mapped one-to-one to the railway sector. However, the key analogy does not concern a company’s position in a supply chain, but rather its responsibility for shaping the ecosystem.

SAP has assumed this responsibility because a stable, vendor-neutral platform is a prerequisite for the success of its own applications. SAP could not—and did not want to—rely solely on suppliers to develop this platform and the necessary collaboration on their own initiative.

In the railway sector, the need for modular, vendor-neutral computing platforms is articulated most clearly by the *Railway Undertakings* (RU) and *Infrastructure Managers* (IM)—that is, the railway companies and infrastructure operators. Through their investment and procurement decisions, they create the decisive market for such solutions. By analogy with the SAP LinuxLab, the railway companies must therefore assume the role of SAP: not as a manufacturer of an operating system or an application, but as the entities responsible for the creation and sustained functionality of the required ecosystem.

If they delegate this task entirely to Siemens, Alstom, Hitachi, or other system suppliers, they should not expect an open and vendor-neutral ecosystem to emerge automatically. Manufacturers necessarily operate within the framework of their own business models. It is up to the rail companies to shape the economic framework in such a way that the development and maintenance of shared open platforms also becomes attractive to suppliers.

In the long term, it makes sense and is necessary for as many rail companies as possible to jointly mobilize the required resources. To get started, however, a comprehensive agreement among several large companies is not necessary. A single railway company, acting as an anchor customer, can enable an initial use case, demonstrate the model, and benefit from a first-mover advantage. This would help avoid lengthy coordination efforts initially. The results should be open and reusable from the outset so that additional companies can join later.

## **The Value the Railway LinuxLab Is Intended to Create**

The applications running on a Safe High Performance Compute Platform will be as diverse as their suppliers, integrators, and operators. The respective responsibilities will depend on the specific application. What these stakeholders have in common, however, is the need for a platform that can be reliably integrated, maintained over the long term, and qualified for its intended use.

The Railway LinuxLab should therefore not become yet another Linux distributor or railway system manufacturer itself. Its value would lie in services that multiple companies can use jointly: defined platform profiles and interfaces, reproducible integration, shared test environments and procedures, traceable quality evidence, and reusable building blocks for safety assurance. Equally important would be procedures for evaluating platform changes and for collaborating with manufacturers and upstream projects.

The boundaries must remain clear: The Lab can generate, consolidate, and make evidence available for reuse. It does not replace independent evaluation, where required, nor does it replace the safety responsibility of those who integrate and operate a specific railway application.

The economic benefit arises not only from shared code. It arises primarily from the fact that integration work, quality assurance, and appropriate safety verifications do not have to be completely repeated for every new product and customer configuration. At the same time, requirements from the railway sector can systematically feed back into the Linux kernel and other open-source projects. The continuous improvement of the shared software base is thus not merely a side effect, but an essential component of the model.

## **Funding and Procurement**

The business case for all commercial activities within the ecosystem is largely shaped by the rail companies. Through their procurement, they are ultimately the source of demand and financial resources. The organizational core of a Railway LinuxLab must therefore be funded primarily by the rail companies. Cost-sharing with manufacturers makes sense and can be organized, for example, as part of a joint project under the umbrella of an open-source foundation. However, this does not relieve the railway companies of their leadership and financial responsibilities.

This direct funding of the lab is only one aspect of the task. For a functioning open-source ecosystem, railway companies must also provide appropriate compensation in their procurement processes when direct or indirect suppliers actively contribute to the further development and long-term maintenance of relevant upstream projects. This includes not only code contributions but also bug fixes, testing, security maintenance, and shareable technical evidence. The corresponding criteria must be appropriately designed and, where necessary, comply with public procurement law.

This applies to activities within the Railway LinuxLab as well as to relevant tenders outside the Lab. Those who benefit from a shared technological foundation should provide economic incentives to ensure that the supply chain contributes to its quality and sustainability.

Funding can kickstart activities or facilitate a transition. However, it cannot replace a sustainably viable business case.

## **A realistic first step—and a long-term goal**

A Railway LinuxLab does not yet exist, and I am not aware of any concrete efforts to establish one. To keep the barrier to initial success as low as possible, the qualification of a Linux-based platform for applications with SIL-2 requirements should not be the first operational goal. Rather, that remains a long-term goal.

A possible starting point would be a reasonably small Linux-based runtime environment for Basic Integrity applications. In the railway sector, there are numerous systems with comparatively low integrity requirements. Whether and to what extent these systems require a correspondingly qualified operating system in actual use depends on the application, its architecture, and the safety justification. This, in particular, can give rise to various sensible use cases.

In the Automated Train project, for example, we did not specifically investigate the effort involved in a Basic Integrity qualification for RHEL. However, we assume that a significant portion of the development and safety evidence already available for ASIL-B certification could be reused for this purpose. This is a plausible working hypothesis, but one that still needs to be verified. The economic viability ultimately depends on whether railroad companies demand such qualified runtime environments and deploy them in real-world applications.

Following an initial successful use case, further tasks could follow, such as the qualification of open-source tools and the expansion of shared platform and verification components.

The long-term goal remains a Linux-based Safe High Performance Compute Platform suitable for applications with SIL-2 requirements. The feasibility study shows why this is not achievable in the short term. However, an ongoing task of the Railway LinuxLab should be to systematically develop the transferability of existing ASIL-B evidence from the automotive industry to railway-specific requirements.

## **Security and Continuous Development**

Another long-term challenge arises from the operation of networked systems. New vulnerabilities, evolving threats, and other technical changes require regular updates throughout the entire lifecycle. The Cyber Resilience Act (CRA) increases regulatory pressure to address vulnerabilities quickly and sets requirements for vulnerability management and reporting processes, among other things. The reporting deadlines specified therein should not be equated with blanket deadlines for installing every CVE patch.

This creates a fundamental challenge for the current practice of functional safety assessment: a software base that has remained virtually unchanged for years is hardly compatible with the security requirements of modern networked systems. The procedures for creating, evaluating, and updating safety case documentation must therefore be further developed so that regular changes—including CVE-related updates—can be managed with reasonable effort.

Exactly what such a continuously updatable qualification and certification process should look like remains to be determined. This is precisely why work on this is necessary. The problem is not specific to the railway sector. Collaboration with the automotive industry and the relevant standards bodies is therefore advisable in order to develop common methods and standards for safety-critical, continuously maintained open-source platforms.

## **Organization and Governance**

A sustainable Railway LinuxLab requires an organizational core with clearly defined responsibilities and staff, as well as the necessary technical testing infrastructure. Decisions regarding funding and priorities, technical development and quality assurance, and independent safety assessments must be clearly and transparently separated from one another.

A project within the framework of an established open-source foundation would be one possible organizational form. There, member companies can provide personnel and resources, and joint committees can steer the work. Models with the foundation’s own project staff, such as those known from the Automotive Grade Linux community, are also viable. Other governance models are equally conceivable.

The specific legal form or location is of secondary importance at this stage. What is crucial is a structure that endures beyond individual funding periods and supply contracts, establishes clear responsibilities, and enables reliable collaboration between both railway companies and manufacturers.

## **A Potential Window of Opportunity for Establishment**

With the expiration of KoPa 35c—which also funded Automated Train—the question arises as to how the insights gained can be further utilized. At the same time, new opportunities for industrial cooperation projects are emerging within the context of European funding initiatives, including IPCEI. Whether a Railway LinuxLab fits into such a specific funding framework would first need to be examined.

This could present a window of opportunity: A time-limited establishment project could set up the organization, implement initial technical services and use cases, and prepare the transition to long-term, financially sustainable operations. The success of such a project would not be measured solely by a demonstrator or a final report, but rather by whether a fully operational lab with real users and a viable funding model subsequently exists.

Ernst Stöckl-Pukall at the Federal Ministry for Economic Affairs and Energy is a potential point of contact for exploring such an initiative. The stakeholders involved have various channels of access to the relevant agencies and, based on their experience with Automated Train and other projects, understand the opportunities and requirements of publicly funded projects. An initial clarification of the appropriate funding framework would not yet require agreement among all potential participants regarding the future organization.

The crucial task, however, would not be merely to launch yet another research project. The goal would be to make targeted use of a limited funding period to build a permanently functional institution based on existing insights, an initial use case, and shared economic responsibility.

## **Concluding Thoughts**

The Railway LinuxLab should not attempt to develop its own Linux distribution for the railway sector. Instead, it should create the conditions under which existing and continuously evolving open-source technology can be used as a reliably integrable, certifiable, and long-term maintainable foundation for railway systems.

This requires technical work, appropriate validation and evaluation procedures, and a sustainable organizational structure. Above all, however, it requires railway companies to take responsibility for shaping this ecosystem. This responsibility cannot be delegated to system suppliers.

Funding could facilitate the establishment of the initiative. Ultimately, whether this results in a viable Railway LinuxLab will not be determined by the funding itself, but by the willingness of railway companies to jointly shape the demand, financing, and economic incentives for an open platform.

