https://arxiv.org/abs/1708.03999
Deep neural networks (DNNs) are one of the most prominent technologies of our time, as they achieve state-of-the-art performance in many machine learning tasks, including but not limited to image classification, text mining, and speech processing. However, recent research on DNNs has indicated ever-increasing concern on the robustness to adversarial examples, especially for security-critical tasks such as traffic sign identification for autonomous driving. Studies have unveiled the vulnerability of a well-trained DNN by demonstrating the ability of generating barely noticeable (to both human and machines) adversarial images that lead to misclassification. Furthermore, researchers have shown that these adversarial images are highly transferable by simply training and attacking a substitute model built upon the target model, known as a black-box attack to DNNs.  
Similar to the setting of training substitute models, in this paper we propose an effective black-box attack that also only has access to the input (images) and the output (confidence scores) of a targeted DNN. However, different from leveraging attack transferability from substitute models, we propose zeroth order optimization (ZOO) based attacks to directly estimate the gradients of the targeted DNN for generating adversarial examples. We use zeroth order stochastic coordinate descent along with dimension reduction, hierarchical attack and importance sampling techniques to efficiently attack black-box models. By exploiting zeroth order optimization, improved attacks to the targeted DNN can be accomplished, sparing the need for training substitute models and avoiding the loss in attack transferability. Experimental results on MNIST, CIFAR10 and ImageNet show that the proposed ZOO attack is as effective as the state-of-the-art white-box attack and significantly outperforms existing black-box attacks via substitute models.

Ссылается на:
[6] John Bradshaw, Alexander G de G Matthews, and Zoubin Ghahramani. 2017.
Adversarial Examples, Uncertainty, and Transfer Testing Robustness in Gaussian
Process Hybrid Deep Networks. arXiv preprint arXiv:1707.02476 (2017).
[[Adversarial Examples Are Not Easily Detected Bypassing Ten Detection Methods 2017]]
[[Towards Evaluating the Robustness of Neural Networks 2017]]
[9] Ivan Evtimov, Kevin Eykholt, Earlence Fernandes, Tadayoshi Kohno, Bo Li, Atul
Prakash, Amir Rahmati, and Dawn Song. 2017. Robust Physical-World Attacks
on Machine Learning Models. arXiv preprint arXiv:1707.08945 (2017).
[10] Reuben Feinman, Ryan R Curtin, Saurabh Shintre, and Andrew B Gardner. 2017.
Detecting Adversarial Samples from Artifacts. arXiv preprint arXiv:1703.00410
(2017).
[11] Saeed Ghadimi and Guanghui Lan. 2013. Stochastic first-and zeroth-order meth-
ods for nonconvex stochastic programming. SIAM Journal on Optimization 23, 4
(2013), 2341–2368.
[12] Ian J Goodfellow, Jonathon Shlens, and Christian Szegedy. 2014. Explaining and
harnessing adversarial examples. arXiv preprint arXiv:1412.6572 (2014).
[13] Kathrin Grosse, Praveen Manoharan, Nicolas Papernot, Michael Backes, and
Patrick McDaniel. 2017. On the (statistical) detection of adversarial examples.
arXiv preprint arXiv:1702.06280 (2017).
[14] Kathrin Grosse, Nicolas Papernot, Praveen Manoharan, Michael Backes, and
Patrick McDaniel. 2016. Adversarial perturbations against deep neural networks
for malware classification. arXiv preprint arXiv:1606.04435 (2016).
[16] Weiwei Hu and Ying Tan. 2017. Black-Box Attacks against RNN based Malware
Detection Algorithms. arXiv preprint arXiv:1705.08131 (2017).
[17] Weiwei Hu and Ying Tan. 2017. Generating Adversarial Malware Examples for
Black-Box Attacks Based on GAN. arXiv preprint arXiv:1702.05983 (2017).
[18] Xiaowei Huang, Marta Kwiatkowska, Sen Wang, and Min Wu. 2016. Safety
verification of deep neural networks. arXiv preprint arXiv:1610.06940 (2016).
[19] Jonghoon Jin, Aysegul Dundar, and Eugenio Culurciello. 2015. Robust convolu-
tional neural networks under adversarial noise. arXiv preprint arXiv:1511.06306
(2015).
[[Adversarial examples in the physical world. 2017]]
[22] Alexey Kurakin, Ian Goodfellow, and Samy Bengio. 2016. Adversarial machine
learning at scale. arXiv preprint arXiv:1611.01236 (2016).
[[Delving into transferable adversarial examples and black-box attacks 2017]]
[[Towards Deep Learning Models Resistant to Adversarial Attacks 2017]]
[28] Jan Hendrik Metzen, Tim Genewein, Volker Fischer, and Bastian Bischoff. 2017.
On detecting adversarial perturbations. arXiv preprint arXiv:1702.04267 (2017).
[[Universal adversarial perturbations 2017]]
[30] Seyed-Mohsen Moosavi-Dezfooli, Alhussein Fawzi, Omar Fawzi, Pascal Frossard,
and Stefano Soatto. 2017. Analysis of universal adversarial perturbations. arXiv
preprint arXiv:1705.09554 (2017).
[[DeepFool a simple and accurate method to fool deep neural networks 2016]]
[32] Yurii Nesterov et al. 2011. Random gradient-free minimization of convex func-
tions. Technical Report. Université catholique de Louvain, Center for Operations
Research and Econometrics (CORE).
[33] Nicolas Papernot and Patrick McDaniel. 2017. Extending Defensive Distillation.
arXiv preprint arXiv:1705.05264 (2017).
[34] Nicolas Papernot, Patrick McDaniel, and Ian Goodfellow. 2016. Transferability
in machine learning: from phenomena to black-box attacks using adversarial
samples. arXiv preprint arXiv:1605.07277 (2016).
[[Practical Black-Box Attacks against Machine Learning 2017]]
[[The limitations of deep learning in adversarial settings 2015]]
[37] Nicolas Papernot, Patrick McDaniel, Ananthram Swami, and Richard Harang.
2016. Crafting adversarial input sequences for recurrent neural networks. In
IEEE Military Communications Conference (MILCOM). 49–54.
[[Distillation as a Defense to Adversarial Perturbations against Deep Neural Networks 2015]]
[[Intriguing properties of neural networks (Szegedy et al., ICLR 2014).]]
[[Ensemble Adversarial Training Attacks and Defenses 2017&2020]]
[42] Weilin Xu, David Evans, and Yanjun Qi. 2017. Feature Squeezing: Detecting
Adversarial Examples in Deep Neural Networks. arXiv preprint arXiv:1704.01155
(2017).
[43] Weilin Xu, David Evans, and Yanjun Qi. 2017. Feature Squeezing Mitigates and
Detects Carlini/Wagner Adversarial Examples. arXiv preprint arXiv:1705.10686
(2017).
[[Efficient Defenses Against Adversarial Attacks 2017]]
[45] Stephan Zheng, Yang Song, Thomas Leung, and Ian Goodfellow. 2016. Improving
the robustness of deep neural networks via stability training. In Proceedings of
the IEEE Conference on Computer Vision and Pattern Recognition. 4480–4488.