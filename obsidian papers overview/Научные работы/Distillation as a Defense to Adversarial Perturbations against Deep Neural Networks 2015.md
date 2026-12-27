https://arxiv.org/abs/1511.04508
Deep learning algorithms have been shown to perform extremely well on many classical machine learning problems. However, recent studies have shown that deep learning, like other machine learning techniques, is vulnerable to adversarial samples: inputs crafted to force a deep neural network (DNN) to provide adversary-selected outputs. Such attacks can seriously undermine the security of the system supported by the DNN, sometimes with devastating consequences. For example, autonomous vehicles can be crashed, illicit or illegal content can bypass content filters, or biometric authentication systems can be manipulated to allow improper access. In this work, we introduce a defensive mechanism called defensive distillation to reduce the effectiveness of adversarial samples on DNNs. We analytically investigate the generalizability and robustness properties granted by the use of defensive distillation when training DNNs. We also empirically study the effectiveness of our defense mechanisms on two DNNs placed in adversarial settings. The study shows that defensive distillation can reduce effectiveness of sample creation from 95% to less than 0.5% on a studied DNN. Such dramatic gains can be explained by the fact that distillation leads gradients used in adversarial sample creation to be reduced by a factor of 10^30. We also find that distillation increases the average minimum number of features that need to be modified to create adversarial samples by about 800% on one of the DNNs we tested.

Ссылается на:
[7] N. Papernot, P. McDaniel, S. Jha, M. Fredrikson, Z. B. Celik, and
A. Swami, “The limitations of deep learning in adversarial settings,”
in Proceedings of the 1st IEEE European Symposium on Security and
Privacy. IEEE, 2016.
[8] C. Szegedy, W. Zaremba, I. Sutskever, J. Bruna, D. Erhan, I. Goodfellow,
and R. Fergus, “Intriguing properties of neural networks,” in Proceedings
of the 2014 International Conference on Learning Representations.
Computational and Biological Learning Society, 2014.[[Intriguing properties of neural networks (Szegedy et al., ICLR 2014).]]
[9] I. J. Goodfellow, J. Shlens, and C. Szegedy, “Explaining and harnessing
adversarial examples,” in Proceedings of the 2015 International Con-
ference on Learning Representations. Computational and Biological
Learning Society, 2015.[[EXPLAINING AND HARNESSING ADVERSARIAL EXAMPLES 2015]]
[12] L. Huang, A. D. Joseph, B. Nelson, B. I. Rubinstein, and J. Tygar, “Ad-
versarial machine learning,” in Proceedings of the 4th ACM workshop
on Security and artificial intelligence. ACM, 2011, pp. 43–58.
[13] B. Biggio, G. Fumera et al., “Pattern recognition systems under attack:
Design issues and research challenges,” International Journal of Pattern
Recognition and Artificial Intelligence, vol. 28, no. 07, p. 1460002, 2014.
[14] B. Biggio, I. Corona, D. Maiorca, B. Nelson et al., “Evasion attacks
against machine learning at test time,” in Machine Learning and
Knowledge Discovery in Databases. Springer, 2013, pp. 387–402.
[15] A. Anjos and S. Marcel, “Counter-measures to photo attacks in face
recognition: a public database and a baseline,” in Proceedings of the
2011 International Joint Conference on Biometrics. IEEE, 2011.
[16] P. Fogla and W. Lee, “Evading network anomaly detection systems:
formal reasoning and practical techniques,” in Proceedings of the 13th
ACM conference on Computer and communications security. ACM,
2006, pp. 59–68.
[17] S. Gu and L. Rigazio, “Towards deep neural network architectures
robust to adversarial examples,” in Proceedings of the 2015 International
Conference on Learning Representations. Computational and Biological
Learning Society, 2015.[[Towards deep neural net-work architectures robust to adversarial examples 2014]]
[29] T. Miyato, S. Maeda, M. Koyama et al., “Distributional smoothing by
virtual adversarial examples,” CoRR, vol. abs/1507.00677, 2015.
[30] A. Fawzi, O. Fawzi, and P. Frossard, “Analysis of classifiers’ robustness
to adversarial perturbations,” in Deep Learning Workshop at ICML 2015.
arXiv preprint arXiv:1502.02590, 2015.
[32] A. Nguyen, J. Yosinski, and J. Clune, “Deep neural networks are easily
fooled: High confidence predictions for unrecognizable images,” in In
Computer Vision and Pattern Recognition (CVPR 2015). IEEE, 2015.[[Deep Neural Networks are Easily Fooled High Confidence Predictions for Unrecognizable Images 2014]]
[38] D. Warde-Farley and I. Goodfellow, “Adversarial perturbations of deep
neural networks,” in Advanced Structured Prediction, T. Hazan, G. Pa-
pandreou, and D. Tarlow, Eds., 2016.
[39] M. Barreno, B. Nelson, A. D. Joseph, and J. Tygar, “The security of
machine learning,” Machine Learning, vol. 81, no. 2, pp. 121–148, 2010.
[40] W. Xu, Y. Qi et al., “Automatically evading classifiers,” in Proceedings
of the 2016 Network and Distributed Systems Symposium, 2016.
[41] M. Barreno, B. Nelson, R. Sears, A. D. Joseph, and J. D. Tygar,
“Can machine learning be secure?” in Proceedings of the 2006 ACM
Symposium on Information, computer and communications security.
ACM, 2006, pp. 16–25.
[42] B. Biggio, G. Fumera, and F. Roli, “Security evaluation of pattern
classifiers under attack,” Knowledge and Data Engineering, IEEE Trans-
actions on, vol. 26, no. 4, pp. 984–996, 2014.
[43] B. Biggio, B. Nelson, and L. Pavel, “Poisoning attacks against support
vector machines,” in Proceedings of the 29th International Conference
on Machine Learning, 2012.
[44] B. Biggio, B. Nelson, and P. Laskov, “Support vector machines under
adversarial label noise.” in ACML, 2011, pp. 97–112.