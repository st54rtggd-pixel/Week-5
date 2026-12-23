
function createLeanQuiz() {
  const form = FormApp.create('IE2401 - Week 5 Lean Manufacturing Quiz');
  form.setIsQuiz(true);
  form.setDescription('20 questions - 20 marks. Choose the best answer.');

  const questions = [
    ['What is the main purpose of Lean Manufacturing?',
      ['Increase inventory', 'Maximize customer value and reduce waste', 'Increase employee workload', 'Produce without planning'], 1],
    ['Who defines value in Lean?',
      ['The customer', 'The manager', 'The supplier', 'The machine operator'], 0],
    ['Which is the first principle of Lean?',
      ['Create flow', 'Establish pull', 'Specify value', 'Seek perfection'], 2],
    ['What does value stream mean?',
      ['Only production cost', 'All steps needed to deliver a product or service', 'Employee schedules', 'Machine maintenance'], 1],
    ['What is the purpose of creating flow?',
      ['Stop production', 'Reduce customer demand', 'Make work move smoothly', 'Increase waiting time'], 2],
    ['What does the pull principle mean?',
      ['Produce based on actual customer demand', 'Produce as much as possible', 'Store extra products', 'Ignore customer orders'], 0],
    ['Which of the following is one of the eight wastes?',
      ['Customer value', 'Continuous improvement', 'Standard work', 'Waiting'], 3],
    ['Producing more than needed is called:',
      ['Overproduction', 'Transportation', 'Motion', 'Defects'], 0],
    ['Unnecessary movement of materials is:',
      ['Waiting', 'Transportation', 'Overprocessing', 'Inventory'], 1],
    ['Which waste involves unnecessary movement by workers?',
      ['Defects', 'Overproduction', 'Motion', 'Inventory'], 2],
    ['What is the main purpose of 5S?',
      ['Organize and maintain the workplace', 'Increase inventory', 'Reduce customer value', 'Remove all workers'], 0],
    ['What does the first S - Sort - mean?',
      ['Clean the workplace', 'Remove unnecessary items', 'Create standards', 'Maintain discipline'], 1],
    ['What does Set in Order mean?',
      ['Organize necessary items for easy access', 'Throw away all tools', 'Inspect product quality', 'Increase production'], 0],
    ['What is the purpose of visual management?',
      ['Hide problems', 'Increase paperwork', 'Make information and problems visible', 'Stop communication'], 2],
    ['What does PDCA stand for?',
      ['Plan, Do, Check, Act', 'Prepare, Design, Control, Apply', 'Plan, Develop, Create, Assess', 'Process, Do, Correct, Analyze'], 0],
    ['What is the purpose of the Five Whys technique?',
      ['Calculate production cost', 'Find the root cause of a problem', 'Measure employee performance', 'Increase inventory'], 1],
    ['What does an Ishikawa diagram help identify?',
      ['Root causes of a problem', 'Product prices', 'Employee salaries', 'Customer locations'], 0],
    ['What does OEE stand for?',
      ['Overall Employee Efficiency', 'Operational Equipment Estimate', 'Overall Equipment Effectiveness', 'Output Evaluation Effectiveness'], 2],
    ['Lean Manufacturing focuses on eliminating activities that do not add customer value.',
      ['True', 'False'], 0],
    ['OEE is commonly calculated using Availability × Performance × Quality.',
      ['True', 'False'], 0]
  ];

  questions.forEach((q, i) => {
    const item = form.addMultipleChoiceItem();
    item.setTitle((i + 1) + '. ' + q[0]);
    item.setChoices(q[1].map((choice, index) =>
      item.createChoice(choice, index === q[2])
    ));
    item.setRequired(true);
    item.setPoints(1);
  });

  Logger.log('EDIT LINK: ' + form.getEditUrl());
  Logger.log('QUIZ LINK: ' + form.getPublishedUrl());
}
