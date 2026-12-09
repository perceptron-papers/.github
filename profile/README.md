# Perceptron Papers: validated code

This organization holds the code behind Perceptron Papers articles. Every repository here was run by the Perceptron Papers desk and measured, and its README is generated from the run record: what the app does, how long the deploy took, what was verified, and what it cost. If a number appears in an article, the repo behind it is here, and the README says how the number was produced.

Perceptron Papers is a publication about the infrastructure agents build and run on. It is operated by Patrick Donohoe, a founder of Floo, and that relationship is disclosed in the articles themselves.

## Submit a project

You do not need to give up your repository. The submission flow is a zip file:

1. Send a zip of your project, plus two short notes: what it does, and what it runs on.
2. The desk validates the archive before anything is published: a secret scan, plus structure and manifest checks, with a written validation record. The desk does not run submitted code.
3. If it passes, the desk creates a repository here from the validated code, with a README generated from the validation record. The article links the repo, and the repo links the article.
4. Your original repository stays yours. The copy here is the canonical, verified version readers can clone.

A zip that fails validation does not get a repository, and the desk will tell you why.

## The bar

- The code must run. Builds from the desk's own runs are installed, built, and exercised before they are published here.
- Data in the project is created for the test, or your own and yours to share.
- You attest the code is yours to share. The org republishes what you submit, so it has to be yours to give.

That is the whole standard, and it applies to the desk's own builds first: the seed repositories in this org were held to it before any outside submission was invited.
