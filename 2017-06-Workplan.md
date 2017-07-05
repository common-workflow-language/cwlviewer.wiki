This is a draft workplan for CWL Viewer during Summer 2017.

![Mark's notes](https://lh3.googleusercontent.com/D_YgZSb6zNVzspKNBy-LZKcr3mZ36obPy-RmTGSNpDKB9vMDfL1eLsRIxFYefZCO1cw7_29mzQMdZVhTtyWNaHxJyFk20KGfsWq7Ckho2KEFJTXzge7IgG2faXJ7DhjJTJLDfzY=w807-h1076-no)

Ideas:

- [x] Use reference implementation's RDF export instead of own JSON parsing
- [x] Command line tool or REST API -> generate diagram
- [ ] Improve Research Object generation - [see here](https://github.com/common-workflow-language/cwlviewer/wiki/Research-Objects)
- [ ] Other import methods than GitHub
- [ ] Visualize nested workflows inline
- [ ] myExperiment integration
- [ ] Workflow comparison
- [ ] table/graph disconnect UX issue?

Main idea is to switch to `cwltool` to parse RDF, then query that for visualization. That means we can then handle CWL from "anywhere", not just GitHub.  We can still recognize GitHub URLs and do the git lookup to find contributors and add links back.